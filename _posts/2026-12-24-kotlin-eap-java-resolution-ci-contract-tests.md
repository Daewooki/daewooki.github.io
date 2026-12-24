---
title: "Kotlin 2.5.20-Beta1 Java source resolution을 CI로 검증하기"
description: "새 Java source resolution을 K2 전환 리스크로 보고, IDE·KGP·JDK·Analysis API·kapt까지 CI 계약 테스트로 격리합니다."
date: 2026-12-24 12:06:44 +0900
categories: ["Languages", "Kotlin"]
tags: ["kotlin", "k2", "gradle", "ci", "kapt", "toolchain"]
render_with_liquid: false
---

## 2.5.20-Beta1의 Java source resolution 변경을 ‘K2 전환 리스크’로 보는 이유

Kotlin 2.x로 넘어오면서 K2 frontend 자체가 팀 생산성을 흔들 수 있는 변수였는데, Kotlin 2.5.20-Beta1은 그 축 위에 또 하나의 변수를 얹었습니다. EAP 변경점으로 **Java source resolution 새 구현이 기본 활성화**되었습니다.[^1]

여기서 말하는 Java source resolution은 단순히 classpath에 있는 `.class`를 읽는 문제가 아니라, 같은 Gradle module 안에 섞여 있는 Java 소스(혹은 generated Java 소스)를 Kotlin compiler가 어떤 규칙으로 읽고, 어떤 타이밍에 심볼/타입 정보를 만들고, Kotlin 코드의 타입 추론과 오버로드 후보 결정에 어떤 입력으로 주는가에 가깝습니다. mixed Kotlin-Java module에서 이 경로가 바뀌면, 다음 범주의 문제가 같은 형태로 터집니다.

- Kotlin 코드에서 Java 타입을 바라볼 때 nullability enhancement 결과가 바뀌거나, raw type / wildcard 처리 결과가 바뀌는 문제
- Java enum / annotation / record / sealed class(최근 Java) 같은 경계 타입에서 member resolution이 달라지는 문제
- 빌드가 되긴 되는데, incremental compilation에서만 깨지는 문제(새 구현이 “약간의 성능 개선”을 언급한 만큼, 내부 캐시/인덱스 경로가 달라졌을 가능성이 큽니다)[^1]
- kapt가 생성한 stub / generated Java를 Kotlin compilation이 바라보는 방식이 바뀌면서 “예전에는 우연히 되던” 순서 의존이 드러나는 문제

이 변화는 결과적으로 K2 전환 리스크에 포함해서 다루는 편이 안전합니다. 이유는 간단합니다.

1) 문제가 생겼을 때 원인을 K2로 단정하기 쉬운데, 실제로는 Java source resolution 경로가 바뀐 영향일 수 있습니다.

2) IDE(Analysis API)·Gradle(Kotlin Gradle Plugin)·annotation processing(kapt/KSP)·lint(detekt/ktlint/커스텀 분석기) 같은 체인이 한 번에 엮여 흔들릴 때, 팀이 대응할 수 있는 유일한 방법은 “원인 후보를 스위치로 쪼개고, CI에서 계약 테스트로 고정”하는 방식뿐입니다.

나는 이걸 기능 플래그가 달린 실험 대상으로 보고, 실패했을 때 바로 꺼서 원래 상태로 돌아갈 수 있게 설계하는 쪽을 선호합니다. Kotlin 2.5.20-Beta1은 그걸 공식적으로 허용하는 모양새(rollback 옵션 제공)를 갖고 있어서 더더욱 그렇습니다.[^1]

## 변경점의 사실관계: 무엇이 바뀌었고, 어떻게 되돌릴 수 있나

Kotlin 공식 EAP 문서의 Kotlin 2.5.20-Beta1 섹션에는, Java source resolution에 대해 다음이 명시되어 있습니다.

- 2.5.20-Beta1에서 Java source code를 resolve하는 새 구현이 도입되었고 기본 활성화입니다.
- mixed Kotlin-Java module의 compilation 성능을 약간 개선할 수 있다고 되어 있습니다.
- 문제가 있으면 이전 구현으로 되돌리는 compiler option이 제공됩니다.[^1]

되돌리기 옵션은 `-Xjava-direct=false` 입니다. Gradle에서는 다음처럼 넣게 안내되어 있습니다.[^1]

```kotlin
// build.gradle.kts
kotlin {
  compilerOptions {
    freeCompilerArgs.add("-Xjava-direct=false")
  }
}
```

YouTrack 이슈(KT-90115)에서도 같은 메시지로 “새 Java source code resolution module을 기본 활성화했고, 문제시 `-Xjava-direct=false`로 fallback”이 언급됩니다.[^2]

이 글에서는 이 옵션을 “문제 생기면 수동으로 넣는 구급약”이 아니라, 실험 자체를 안전하게 만드는 롤백 스위치로 다룹니다.

한 가지 더. 2.5.20-Beta1은 Kotlin Gradle plugin portal 기준 생성일이 2026-12-22로 잡혀 있습니다. EAP 문서의 릴리스 날짜(2026-12-22)와 흐름이 맞습니다.[^3]

## EAP 도입에서 반복되는 실패 지점들

실패 패턴은 대부분 새 기능 자체보다는 “툴체인 불일치”에서 시작합니다. Kotlin EAP는 특히 그렇습니다. 팀이 겪는 증상은 각자 달라 보이는데, 실은 다음 체크리스트 몇 개로 대부분 정리됩니다.

### IDE와 Kotlin Gradle Plugin 버전 불일치

Kotlin EAP 문서에는 업데이트 방법으로 “IDE를 최신으로 업데이트하고, build script의 Kotlin 버전을 2.5.20-Beta1로 바꾸라”는 지침이 들어 있습니다.[^1]

이 문장을 실무적으로 해석하면 다음과 같습니다.

- IDE에서 Kotlin plugin(또는 IDE에 번들된 Kotlin)이 EAP 버전을 이해하지 못하면, 빨간 줄과 잘못된 inspection이 늘어납니다.
- 더 위험한 경우는, IDE가 내부적으로 돌리는 분석/컴파일 경로와 Gradle이 실제로 돌리는 컴파일 경로가 달라져서 “IDE에서는 에러인데 CI는 통과” 혹은 반대로 “IDE는 멀쩡한데 CI만 실패” 같은 상황이 생깁니다.

나는 이 단계에서 가장 먼저 “IDE의 Build/Run을 Gradle로 고정”하는 편입니다. IDE 번들 compiler로 무언가를 돌리는 순간 버전 불일치가 실제 산출물까지 침투합니다. 이건 Kotlin 문제가 아니라 운영 문제입니다.

### CI 빌드 머신 JDK: toolchain과 runtime JDK를 혼동하는 문제

Kotlin 2.5.x 호환성 가이드에는, Kotlin 2.5.0부터 Kotlin compiler를 실행하는 최소 runtime JDK가 JDK 8에서 JDK 17로 올라갔다고 명시되어 있습니다. 그리고 2.5.20-Beta1부터는 JDK 17 이상이 최소 runtime이 되며, 임시 완화 옵션 `-Xallow-pre-17-runtime-jdk`는 deprecate 흐름으로 들어갑니다.[^4]

여기서 흔히 하는 실수는 다음입니다.

- `kotlin { jvmToolchain(17) }`를 설정했으니 CI에서 Kotlin compiler도 17로 돌겠지라고 믿습니다.
- 실제로는 Gradle daemon이 어떤 JDK로 실행되는지가 Kotlin compiler runtime을 결정합니다.

Kotlin Gradle 설정 문서에 “Kotlin compiler는 항상 Gradle daemon이 실행되는 JDK에서 동작한다”는 취지의 설명이 들어 있습니다.[^5]

정리하면, 아래 둘은 별개입니다.

- toolchain: `jvmTarget`, `-jdk-home` 계열(생성 바이트코드 타겟/컴파일 classpath의 JDK)
- runtime JDK: Gradle 자체와 Kotlin compiler process를 실행하는 JDK

EAP 실험에서 JDK 이슈가 섞이면, 새 Java source resolution의 문제인지, JDK 문제인지 분리가 안 됩니다. 그래서 나는 EAP 실험을 시작할 때, “우선 runtime JDK를 고정”하고 시작합니다.

### Analysis API / FIR 기반 도구의 깨짐: 버전 pinning이 안 되어 있으면 터집니다

IDE plugin, detekt 같은 분석기, 사내 커스텀 rule 엔진, 코드 생성기 일부는 Kotlin compiler 내부 API 또는 Analysis API 위에 올라가 있습니다. 이 레이어는 minor version에서도 깨질 수 있습니다.

YouTrack 이슈(KT-88573)는 Analysis API의 `-for-ide` 계열 JAR과 release build의 `kotlin-compiler` artifact가 “classpath-incompatible”하다고 명시적으로 말합니다. 즉, 내부를 쓰는 도구는 “같은 minor여도 깨질 수 있다”는 전제를 가져야 합니다.[^6]

EAP를 넣었는데 detekt가 죽거나, IDE 기능이 무너지는 건 새로운 Java resolution이 나빠서가 아니라 “분석기 버전이 Kotlin 버전을 따라오지 못했기 때문”일 가능성이 꽤 높습니다.

실무적으로는 다음이 핵심입니다.

- 분석기가 Kotlin compiler internals/Analysis API에 의존한다면, Kotlin 버전을 올릴 때 분석기 버전도 같이 올릴 수 있어야 합니다.
- 올릴 수 없다면, EAP 실험에서는 해당 분석기를 일단 CI에서 제외하거나(격리), 실패를 예상된 실패로 기록할 수 있어야 합니다.

### annotation processor: kapt, KSP, 그리고 Java source resolution 변화가 만나는 지점

kapt는 Java annotation processing 세계와 Kotlin compiler를 이어붙이기 위해 stub/generate를 수행합니다. 이 과정에서 “Java 소스”의 형태로 들어오는 generated code가 생기고, mixed source set에서는 그 Java source를 Kotlin이 다시 resolve합니다.

2.5.20-Beta1의 변경점이 바로 그 resolve 경로이기 때문에, kapt가 끼어 있는 프로젝트는 체감 리스크가 더 커집니다.

여기서 리스크의 현실적인 형태는 보통 이런 것들입니다.

- 특정 module만 실패(대개 kapt가 있는 module)
- clean build는 통과, incremental build에서만 실패
- local은 통과, CI는 실패(Gradle cache/parallelism/JDK 차이)

그래서 EAP 실험을 “컴파일만 해보자”로 끝내면, 나중에 실제 전환 시점에 더 크게 터집니다.

## ‘실험 → 격리 → 확대’를 위한 CI 계약 테스트 전략

나는 EAP 도입을 배포 전 카나리처럼 다룹니다. 기능을 믿고 들어가기보다, 실패를 빠르게 재현하고 원인을 분리할 수 있는 형태로 CI를 먼저 바꿉니다.

핵심은 계약 테스트라는 말을 엄숙하게 쓰는 게 아니라, “우리가 Kotlin/Java 빌드 체인에 기대하는 계약을 CI에서 자동으로 확인”하는 겁니다.

### 계약(Contract)을 정의하는 방식

Kotlin EAP 실험에서 내가 보통 고정하는 계약은 다음입니다.

1) mixed module compilation이 clean/incremental 모두 성공한다.

2) kapt를 쓰는 module에서 generated source를 Kotlin이 정상적으로 참조한다.

3) 테스트가 통과한다(컴파일만 되는 건 의미가 없습니다).

4) configuration cache / build cache를 켠 상태에서도 재현 가능하게 동작한다(속도보다 재현성이 먼저입니다).

5) 롤백 플래그로 “원래 동작”을 CI 한 job에서 바로 확인 가능하다.

이 중 5번이 특히 중요합니다. 새 Java source resolution이 켜진 job이 실패했을 때, 같은 커밋에서 `-Xjava-direct=false`만 토글해서 통과하면 “새 구현 쪽 리그레션”으로 분류하기가 쉬워집니다.

### CI matrix를 ‘원인 후보 축’ 기준으로 나누기

실무에서 EAP가 실패하는 축은 크게 3개입니다.

- Kotlin 버전(EAP vs stable)
- Java source resolution 스위치(`-Xjava-direct`)
- runtime JDK(Gradle daemon이 어떤 JDK로 도는지)

Kotlin 2.5.20-Beta1은 runtime JDK가 JDK 17 이상이어야 합니다.[^4]

그래서 실험 matrix를 만들 때도 “JDK 11을 넣어보자” 같은 축은 애초에 의미가 없습니다. 대신 JDK 17과 21(혹은 팀 표준 LTS)을 두고 재현성 관점에서만 나눕니다.

## 실행 가능한 샘플: mixed Kotlin/Java + kapt를 CI에서 토글 검증하기

여기서는 새 Java source resolution을 실험할 때 최소한 확보해야 하는 재현 장치를 한 번에 넣습니다.

- 같은 module에 Kotlin + Java 소스가 함께 존재
- kapt로 Java 코드를 생성하고, Kotlin이 그 generated Java를 참조
- `-Xjava-direct=false` 롤백 플래그를 Gradle property로 토글
- clean build와 incremental build를 CI에서 둘 다 수행

### 프로젝트 구조

```
.
├─ settings.gradle.kts
├─ gradle.properties
├─ build.gradle.kts
├─ processor/
│  ├─ build.gradle.kts
│  └─ src/main/java/.../GenerateHelloProcessor.java
└─ app/
   ├─ build.gradle.kts
   ├─ src/main/java/.../JavaApi.java
   ├─ src/main/kotlin/.../UseGenerated.kt
   └─ src/test/kotlin/.../ContractTest.kt
```

Gradle은 wrapper를 쓰는 전제가 안전합니다. Kotlin Gradle plugin과 Kotlin은 같은 버전 넘버링을 쓴다고 문서에 명시되어 있어서, 여기서는 plugin 버전만 고정하면 compiler도 같은 버전으로 묶입니다.[^5]

### settings.gradle.kts

```kotlin
rootProject.name = "kotlin-java-resolution-contract"
include(":processor")
include(":app")
```

### 루트 build.gradle.kts

```kotlin
plugins {
  // root에는 Kotlin을 직접 적용하지 않고, subproject에서만 적용해도 됩니다.
}

allprojects {
  repositories {
    mavenCentral()
  }
}
```

### gradle.properties

```properties
org.gradle.caching=true
org.gradle.parallel=true

# 실험 스위치: true면 rollback을 끄고(새 구현 유지), false면 rollback 옵션을 켭니다.
# 기본값을 'true'로 두면, EAP 실험 branch에서 명시적으로 false를 넣어 회귀를 확인하기 쉽습니다.
kotlin.javaDirect.enabled=true
```

여기서 naming을 `enabled`로 했지만, 실제 의미는 “새 Java direct 구현을 쓸지”입니다. Kotlin 쪽 옵션이 `-Xjava-direct=false`로 설계되어 있어서, 실험 스위치는 오히려 헷갈리기 쉬운 방향으로 생깁니다. 팀 규칙으로 변수명을 통일하는 편이 낫습니다.

### processor/build.gradle.kts (Java annotation processor)

```kotlin
plugins {
  `java-library`
}

java {
  toolchain {
    languageVersion.set(JavaLanguageVersion.of(17))
  }
}

dependencies {
  // JDK만으로도 annotation processing API는 접근 가능하지만,
  // 구현에서 javax.annotation.processing.* 등을 씁니다.
}
```

### processor/src/main/java/.../GenerateHelloProcessor.java

```java
package example.processor;

import javax.annotation.processing.*;
import javax.lang.model.SourceVersion;
import javax.lang.model.element.*;
import javax.tools.JavaFileObject;
import java.io.Writer;
import java.util.Set;

@SupportedAnnotationTypes("example.processor.GenerateHello")
@SupportedSourceVersion(SourceVersion.RELEASE_17)
public class GenerateHelloProcessor extends AbstractProcessor {
  @Override
  public boolean process(Set<? extends TypeElement> annotations, RoundEnvironment roundEnv) {
    for (Element e : roundEnv.getElementsAnnotatedWith(GenerateHello.class)) {
      String pkg = processingEnv.getElementUtils().getPackageOf(e).getQualifiedName().toString();
      String cls = e.getSimpleName().toString();
      String generated = cls + "Hello";

      try {
        JavaFileObject file = processingEnv.getFiler().createSourceFile(pkg + "." + generated, e);
        try (Writer w = file.openWriter()) {
          w.write("package " + pkg + ";\n");
          w.write("public final class " + generated + " {\n");
          w.write("  public static String message() { return \"hello-from-processor\"; }\n");
          w.write("}\n");
        }
      } catch (Exception ex) {
        throw new RuntimeException(ex);
      }
    }
    return false;
  }
}
```

그리고 annotation 정의:

```java
package example.processor;

import java.lang.annotation.*;

@Target(ElementType.TYPE)
@Retention(RetentionPolicy.SOURCE)
public @interface GenerateHello {
}
```

### app/build.gradle.kts (mixed Kotlin/Java + kapt)

```kotlin
import org.jetbrains.kotlin.gradle.dsl.KotlinVersion

plugins {
  id("org.jetbrains.kotlin.jvm") version "2.5.20-Beta1"
  id("org.jetbrains.kotlin.kapt") version "2.5.20-Beta1"
  id("java")
}

java {
  toolchain {
    languageVersion.set(JavaLanguageVersion.of(17))
  }
}

kotlin {
  // Kotlin EAP 실험에서 가장 먼저 고정하는 것 중 하나가 이 영역입니다.
  // languageVersion을 굳이 내리지 않고 compiler만 올릴 수도 있지만,
  // 이 글의 목표는 Java resolution 변화 리스크를 보는 것이므로 기본값을 둡니다.

  compilerOptions {
    jvmTarget.set(org.jetbrains.kotlin.gradle.dsl.JvmTarget.JVM_17)

    val javaDirectEnabled = providers.gradleProperty("kotlin.javaDirect.enabled")
      .map { it.toBoolean() }
      .orElse(true)

    // kotlin.javaDirect.enabled=false면 rollback 옵션을 켭니다.
    if (!javaDirectEnabled.get()) {
      freeCompilerArgs.add("-Xjava-direct=false")
    }
  }
}

dependencies {
  implementation(kotlin("stdlib"))

  kapt(project(":processor"))

  testImplementation(kotlin("test"))
}

tasks.test {
  useJUnitPlatform()
}
```

여기서는 plugin을 portal에서 안내하는 형태 그대로 씁니다. Gradle plugin portal에는 `id("org.jetbrains.kotlin.jvm") version "2.5.20-Beta1"` 같은 예시가 명시되어 있습니다.[^3]

### app/src/main/java/.../JavaApi.java (같은 module의 Java 소스)

```java
package example.app;

public final class JavaApi {
  private JavaApi() {}

  public static String join(String a, String b) {
    return a + ":" + b;
  }
}
```

### app/src/main/kotlin/.../UseGenerated.kt

```kotlin
package example.app

import example.processor.GenerateHello

@GenerateHello
class Marker

object UseGenerated {
  fun contract(): String {
    // generated Java: example.app.MarkerHello
    val generated = MarkerHello.message()

    // same-module Java source
    val j = JavaApi.join("kotlin", generated)

    return j
  }
}
```

### app/src/test/kotlin/.../ContractTest.kt

```kotlin
package example.app

import kotlin.test.Test
import kotlin.test.assertEquals

class ContractTest {
  @Test
  fun `generated java and java source are resolved consistently`() {
    assertEquals("kotlin:hello-from-processor", UseGenerated.contract())
  }
}
```

이 테스트는 단순하지만, EAP에서 가장 자주 깨지는 경계(생성된 Java 소스 + 같은 module의 Java 소스 + Kotlin)라는 점에서 계약 테스트로 쓸 가치가 있습니다.

### 로컬 실행 명령과 예상 결과

```bash
./gradlew :app:clean :app:test
```

성공하면 대략 아래처럼 끝납니다.

```
BUILD SUCCESSFUL in ...
... tasks executed
```

rollback을 켠(이전 구현으로 되돌린) 실험도 같은 커밋에서 바로 돌립니다.

```bash
./gradlew :app:clean :app:test -Pkotlin.javaDirect.enabled=false
```

이 두 커맨드가 같은 커밋에서 각각 성공/실패로 갈리면, 원인 후보가 급격히 줄어듭니다.

- `enabled=true`만 실패: 새 Java source resolution 경로의 회귀 가능성이 큼
- 둘 다 실패: EAP 버전 자체, JDK, kapt, 혹은 다른 의존성 깨짐
- 둘 다 성공인데 팀 프로젝트만 실패: 프로젝트 특이사항(멀티모듈, sourceSet 구성, generated source 디렉터리, annotation processor, shading) 쪽으로 의심 축을 이동

## CI에서 clean + incremental을 같이 때리는 이유

mixed Kotlin-Java module에서 가장 지저분한 버그는 clean build에서는 가려지고, incremental에서만 드러납니다. Java source resolution 새 구현이 “약간의 성능 개선”을 언급한 것도, 내부적으로 뭔가를 더 잘 캐시하거나 더 늦게/빨리 resolve하는 경로가 생겼다는 뜻에 가깝습니다.[^1]

그래서 CI 계약 테스트는 두 번 때립니다.

1) clean build
2) 변경이 일부만 반영된 상태에서의 incremental build

incremental을 의도적으로 만들려면, CI에서 한 번 빌드한 뒤 소스 한 줄을 바꾸고 다시 빌드하는 식의 인위적 절차가 필요합니다. 다만 그건 pipeline 시간이 늘어납니다. 나는 보통 타협으로 다음을 씁니다.

- 1차 job: `clean test`
- 2차 job: `test`만(캐시/증분의 영향을 받을 확률이 높음)

## GitHub Actions 예시: Kotlin 버전 + javaDirect + runtime JDK matrix

아래는 최소 단위의 예시입니다.

- JDK 17 / 21로 Gradle daemon runtime을 고정
- `kotlin.javaDirect.enabled` 토글
- 같은 커밋에 대해 네 조합을 병렬 실행

```yaml
name: kotlin-eap-contract

on:
  pull_request:
  push:

jobs:
  contract:
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        jdk: [17, 21]
        javaDirect: [true, false]

    steps:
      - uses: actions/checkout@v4

      - name: Set up JDK
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: ${{ matrix.jdk }}

      - name: Gradle cache
        uses: gradle/actions/setup-gradle@v4

      - name: Contract test (clean)
        run: |
          ./gradlew :app:clean :app:test -Pkotlin.javaDirect.enabled=${{ matrix.javaDirect }}

      - name: Contract test (incremental-ish)
        run: |
          ./gradlew :app:test -Pkotlin.javaDirect.enabled=${{ matrix.javaDirect }}
```

Kotlin 2.5.20 계열에서 runtime JDK는 17 이상이어야 하므로, `matrix.jdk`에 11 같은 값을 넣는 순간 그 job은 “기능 회귀”가 아니라 “환경 위반”으로만 실패합니다. 이런 노이즈는 실험의 가치를 깎습니다. Kotlin 호환성 가이드에서 이 요구사항을 명시합니다.[^4]

## EAP 실험을 안전하게 만드는 운영 체크리스트

여기부터가 팀 단위에서 중요한 부분입니다. 개인이 로컬에서 EAP를 찍어보는 것과, 팀이 CI에 넣고 점진적으로 전환하는 건 완전히 다른 문제입니다.

### 1) IDE/Gradle 경로를 분리하고, 산출물 기준을 Gradle로 고정

- IDE는 분석 도구일 뿐, 산출물의 정의는 Gradle로 고정합니다.
- Kotlin EAP 문서가 IDE 업데이트를 요구하는 건 “IDE에서도 제대로 보려면”이라는 의미입니다. 그렇다고 IDE 컴파일 경로를 신뢰하면, 버전 불일치가 현실이 됩니다.[^1]

### 2) Kotlin 버전 pinning: plugin 하나만 올리는 게 아니라, 함께 움직이는 것들을 문서화

Kotlin을 올릴 때 같이 흔들리는 축을 팀 문서에 박아둡니다.

- Kotlin Gradle plugin 버전
- kapt/KSP 버전
- detekt/ktlint 및 Kotlin parser/Analysis API 의존 버전
- IDE 버전(최소 권장)

Analysis API 계열은 내부 의존이 강하고 minor에서도 깨질 수 있다는 경고성 사례가 이미 공개 이슈로 존재합니다.[^6]

### 3) 빌드 머신 JDK는 “toolchain”이 아니라 “Gradle runtime”으로 고정

- Gradle daemon JDK를 고정하지 않으면, 로컬과 CI의 차이가 매번 불거집니다.
- Kotlin 2.5.x부터는 그 차이가 곧바로 build 실패로 바뀔 수 있습니다(최소 runtime JDK 17).[^4]

내 경우는 CI의 JDK를 먼저 올리고, 그 다음에 Kotlin EAP를 넣습니다. 순서를 거꾸로 하면 실패 원인이 섞입니다.

### 4) 롤백 스위치를 PR 단위로 켜고 끌 수 있게 만들기

`-Xjava-direct=false`는 단순히 “문제 생기면 추가”가 아니라, 실험을 위한 토글로 써야 합니다. Kotlin EAP 문서 자체가 fallback을 안내하고 있기 때문에, 팀이 스위치로 쓰는 게 자연스럽습니다.[^1]

- 기본 브랜치: 새 구현(기본값)을 그대로 둠
- 실험 브랜치/실험 job: `-Pkotlin.javaDirect.enabled=false`로 이전 구현을 강제로 켬
- 장애 시: 반대로 기본 브랜치에서 이전 구현으로 롤백할 수 있게 플래그 경로를 유지

이렇게 하면 “새 구현이 문제인지”를 하루 안에 분리할 수 있습니다.

### 5) 실패를 ‘분류’해서 처리: 컴파일러 회귀 vs 툴링 회귀 vs 환경 회귀

EAP 실패를 한 덩어리로 보면 대응이 느려집니다.

- 환경 회귀: JDK 17 미만, Gradle daemon JDK 꼬임, CI 이미지 차이
- 툴링 회귀: detekt/IDE/Analysis API 계열, annotation processor 호환
- 컴파일러 회귀: `-Xjava-direct=false`로 되돌리면 사라지는 유형

특히 마지막 유형은 JetBrains에 리포트할 가치가 높습니다. YouTrack에도 “문제시 fallback 후 리포트”를 유도합니다.[^1]

## 반론과 회의론: 그냥 stable 나오면 올리면 되는 것 아닌가

팀에서 종종 나오는 반론은 두 가지입니다.

1) EAP는 어차피 불안정하다. stable 나오면 그때 하면 된다.

2) Java source resolution 변경은 성능 약간 좋아지는 수준이라는데, 큰 일일까.

둘 다 일리가 있지만, Kotlin 2.x 이후 현실은 조금 다릅니다.

- stable이 나와도 mixed Kotlin-Java + kapt + 분석기 조합은 “한 번에 올리면 터진다”가 기본값에 가깝습니다.
- 게다가 이번 변경은 기본 활성화입니다. 즉 stable에 들어왔을 때 피할 수 없는 경로가 될 확률이 높습니다(이미 2.5.20-Beta1에서 default).[^1]
- 그리고 fallback이 공식적으로 제공된다는 건, JetBrains도 이 변경이 호환성 리스크를 가질 수 있음을 인정하고 안전장치를 둔 형태로 해석하는 편이 실무적으로 맞습니다.

그래서 나는 EAP를 “기능을 빨리 쓰기 위한 도구”라기보다, “전환을 안전하게 하기 위한 조기 경보 장치”로 씁니다.

## 도입 판단 기준

Kotlin 2.5.20-Beta1의 새 Java source resolution을 팀 단위로 실험할 때, 내가 최종적으로 보는 기준은 다음입니다.

- `-Xjava-direct=false`와 상관없이, 우리 핵심 mixed module(보통 Spring 모듈, Android 모듈, kapt가 있는 모듈)이 clean/incremental 모두 통과한다.
- CI runtime JDK가 17 이상으로 정리되어 있고, 로컬/CI에서 재현 가능한 상태다. Kotlin 2.5.x에서 이 전제가 깨지면 전환 자체가 의미가 없다.[^4]
- 분석 도구(detekt/사내 rule/IDE)가 흔들린다면, 전환 타이밍을 빌드 체인과 분리해서 계획할 수 있다. Analysis API 계열은 minor에서도 깨질 수 있으니, 이 영역은 특히 pinning과 격리가 필요하다.[^6]

이 세 가지가 만족되면, EAP는 ‘도입’이 아니라 ‘전환 준비의 자동화’로서 제 역할을 합니다.

## 참고 자료

- [What’s new in Kotlin 2.5.20-Beta1](https://kotlinlang.org/docs/whatsnew-eap.html)
- [Kotlin GitHub releases](https://github.com/jetbrains/kotlin/releases)
- [Gradle plugin portal: org.jetbrains.kotlin.jvm 2.5.20-Beta1](https://plugins.gradle.org/plugin/org.jetbrains.kotlin.jvm/2.5.20-Beta1)
- [KT-90115: Switch on Java direct by default from 2.5.20](https://youtrack.jetbrains.com/issue/KT-90115)
- [Compatibility guide for Kotlin 2.5.x (minimum runtime JDK 17)](https://kotlinlang.org/docs/compatibility-guide-25.html)
- [Kotlin compiler options reference](https://kotlinlang.org/docs/compiler-reference.html)
- [Kotlin Gradle project configuration guide](https://kotlinlang.org/docs/gradle-configure-project.html)
- [Java 27 GA 업그레이드 전략을 나누는 법](https://daewooki.github.io/posts/java-27-upgrade-runbook-strategy/)
- [Spring Boot 4.1.2 업그레이드 운영 템플릿](https://daewooki.github.io/posts/spring-boot-412-patch-upgrade-runbook/)
- [Gradle 9.9.3 Kotlin DSL incremental compilation 조건](https://daewooki.github.io/posts/gradle-kotlin-dsl-incremental-compilation/)

[^1]: <https://kotlinlang.org/docs/whatsnew-eap.html>
[^2]: <https://youtrack.jetbrains.com/issue/KT-90115>
[^3]: <https://plugins.gradle.org/plugin/org.jetbrains.kotlin.jvm/2.5.20-Beta1>
[^4]: <https://kotlinlang.org/docs/compatibility-guide-25.html>
[^5]: <https://kotlinlang.org/docs/gradle-configure-project.html>
[^6]: <https://youtrack.jetbrains.com/issue/KT-88573/Analysis-API-Standalone-kotlin-compiler-for-ide-artifacts-are-classpath-incompatible-since-2.4.20-Beta1>

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
