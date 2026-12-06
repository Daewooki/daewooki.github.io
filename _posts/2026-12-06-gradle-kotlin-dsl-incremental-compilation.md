---
title: "Gradle 9.9.3 Kotlin DSL incremental compilation이 빨라지는 조건"
description: "buildSrc/Included Build 변경으로 스크립트가 재컴파일될 때, ‘최대 65%’가 나오는 구조와 측정법을 정리합니다."
date: 2026-12-06 12:38:29 +0900
categories: ["Tools", "Gradle"]
tags: ["gradle", "kotlin-dsl", "buildsrc", "monorepo", "gradle-profiler"]
render_with_liquid: false
---

## 65%가 의미 있는 순간: **스크립트가 다시 컴파일되는 날**

Gradle 9.9.3(2026-11-27 릴리스)는 Kotlin DSL 스크립트 컴파일 경로를 Kotlin Build Tools API로 전환하면서, buildSrc 또는 included build 변경 뒤 발생하는 Kotlin DSL 스크립트 재컴파일이 성능 테스트 기준 최대 65%까지 빨라질 수 있다고 명시합니다. 단서가 같이 붙습니다. “스크립트를 거의 재컴파일하지 않는 빌드는 변화가 없다”는 문장까지 릴리스 노트에 같이 있습니다.[^1]

이 문장 하나로, 이 개선이 체감되는 팀/레포의 윤곽이 결정됩니다.

- 스크립트 재컴파일이 자주 일어나야 합니다.
- 스크립트 재컴파일이 일어나는 날의 비용이 커야 합니다.
- 그리고 그 비용이 “실행 단계(task 실행)”가 아니라 “구성 단계(configuration)에서의 Kotlin DSL 컴파일”이어야 합니다.

여기서 말하는 “재컴파일”은 보통 다음 두 이벤트에서 폭발합니다.

1) buildSrc 또는 build-logic 같은 included build의 API/ABI가 바뀌는 변경(릴리스 노트 표현으로는 signature change)[^1]

2) 모노레포에서 공용 convention plugin(사내 표준 플러그인), precompiled script plugin, 또는 Settings 단계에서 쓰는 플러그인 로직이 자주 바뀌는 개발 문화

즉, 이 성능 개선은 “clean checkout”이나 “캐시/daemon이 비어 있는” 콜드 스타트에 대한 만능 해결이 아니라, build logic를 자주 만지는 팀이 겪는 병목(특히 buildSrc/포함 빌드 변경 후 피드백 루프)을 겨냥합니다.

Gradle 쪽에서도 이 개선을 “buildSrc 또는 included build 변경 뒤 스크립트를 다시 컴파일할 때만” 강조하고 있습니다.[^1]

이 글은 그 조건을 더 쪼개서, 내 팀에서 **최대 65% 더 빠름**이 나올 법한 구조를 어떻게 만들고, 무엇을 어떻게 재고, 모노레포에서는 이 종류의 변경을 어떻게 운영 이벤트로 다룰지 정리합니다. 숫자를 그대로 믿지 않는 방향으로 씁니다.

## Kotlin DSL 컴파일이 왜 buildSrc/Included Build에서 터지는가

Kotlin DSL 스크립트(`build.gradle.kts`, `settings.gradle.kts`, 그리고 precompiled script plugin의 `.gradle.kts`)는 “텍스트”가 아니라 컴파일되는 Kotlin 코드입니다. Gradle이 구성 단계에서 스크립트를 컴파일하고 실행합니다.[^2]

문제는 여기서 “스크립트의 컴파일 클래스패스(script classpath)”가 buildSrc나 included build의 산출물과 강하게 연결된다는 점입니다.

- buildSrc는 Gradle이 자동으로 포함시키는 특수한 build이며(사실상 included build처럼 취급됨), 그 결과물이 모든 빌드 스크립트의 클래스패스에 들어갑니다.[^3]
- included build(예: `build-logic`)도 마찬가지로, 거기서 제공하는 플러그인/타입이 스크립트 컴파일과 타입 안전 접근자(type-safe accessors)에 영향을 줍니다.

Kotlin DSL이 특히 민감한 이유는 Gradle 문서 자체가 인정합니다.

- Kotlin DSL은 첫 사용이 Groovy DSL보다 느린 편이고
- buildSrc 변경은 build-script caching을 무효화시키는 영향을 주며
- 그 핵심 이유로 Kotlin DSL 스크립트 컴파일이 느리다는 점을 직접 언급합니다.[^4]

그리고 이 지점에서 “script compilation avoidance”가 등장합니다.

Gradle 6.8 릴리스 노트는 Kotlin DSL 스크립트 컴파일 회피(avoidance)를 도입하면서, buildSrc의 변경이 있어도 ABI에 영향이 없는 경우라면 스크립트 재컴파일을 건너뛸 수 있다고 설명합니다. 즉 “build logic가 바뀌었다”와 “스크립트가 다시 컴파일돼야 한다” 사이를 ABI 기준으로 끊어 주는 장치가 이미 있었습니다.[^5]

이번 9.9.x의 포인트는, “어쨌든 다시 컴파일해야 하는 날”을 더 싸게 만든 것입니다.

- avoidance는 “재컴파일 여부”를 줄여 주는 기술이고
- incremental compilation은 “재컴파일이 필요할 때 드는 비용”을 줄여 주는 기술입니다.

둘이 겹치는 구간이 buildSrc/포함 빌드 개발이 잦은 팀의 피드백 루프입니다.

## Gradle 9.9.3에서 바뀐 것: Kotlin Build Tools API로 스크립트 컴파일

Gradle 9.9.3 릴리스 노트의 해당 문단은 핵심을 꽤 정확히 말합니다.

- Kotlin DSL 스크립트는 Kotlin Build Tools API로 컴파일된다.
- 그래서 build script에도 incremental compilation을 쓸 수 있게 됐다.
- buildSrc 또는 included build의 signature change로 스크립트를 다시 컴파일해야 할 때, 영향 받은 부분만 다시 컴파일한다.
- 대규모 멀티 프로젝트 성능 테스트에서 재컴파일이 65% 더 빨랐다.
- 스크립트를 거의 재컴파일하지 않는 빌드는 변화가 없다.[^1]

Kotlin Build Tools API는 JetBrains가 “빌드 시스템이 Kotlin 컴파일을 제대로 통합하려면 incremental compilation, compiler plugins, daemon 등 고려할 게 많다”는 문제의식에서 만든 인터페이스로 설명합니다.[^6]

Kotlin 2.4 라인의 변경 로그에서도 Build Tools API 쪽 incremental compilation이 “non-source change(컴파일 옵션이나 Kotlin 버전 변경 등)까지 추적”하는 방향으로 발전했다고 언급합니다. 스크립트 컴파일도 결국 빌드 도구 통합의 일부라서, Gradle이 이 경로로 옮겨 간 게 자연스럽습니다.[^7]

여기서 중요한 관찰은 하나입니다.

- Gradle이 말하는 속도 개선은 “task의 incremental build”가 아닙니다.
- “Kotlin DSL 스크립트 컴파일”이라는, 구성 단계에서 발생하는 오버헤드 최적화입니다.

그래서 빌드 캐시(remote/local)나 `UP-TO-DATE`가 아무리 잘 떠도, build logic 변경 직후에는 구성 단계에서 긴 정체를 겪는 팀이 많았습니다. 이 개선은 그 구간을 노립니다.

## buildSrc를 남길지, build-logic included build로 옮길지: 분리 설계의 기준

Gradle은 문서에서 build logic의 선호 위치를 꽤 명확히 씁니다. “선호되는 위치는 buildSrc가 아니라 included build(보통 `build-logic`)”라고 합니다.[^8]

여기서 “선호”는 단순 유행이 아니라, 성능/유지보수/운영 측면의 결이 다릅니다.

### buildSrc의 장점과, 병목이 커지는 구조

buildSrc는 편합니다.

- 루트에 `buildSrc/`만 만들면 자동 포함됩니다.[^3]
- 별도 `includeBuild(...)`나 `pluginManagement` 세팅 없이도 공용 코드를 스크립트에서 바로 쓸 수 있습니다.

하지만 buildSrc는 “자동 포함”인 만큼, 전파 범위를 내가 통제하기 어렵습니다.

- 작은 변경이 전체 스크립트 컴파일 클래스패스에 영향을 주기 쉽습니다.
- 모노레포에서 buildSrc가 공용 유틸리티/컨벤션/플러그인/코드젠을 다 품기 시작하면, 스크립트 재컴파일이 릴리스 이벤트처럼 느껴질 정도로 커집니다.

Gradle 문서가 “buildSrc phase가 너무 오래 걸리면 별도 프로젝트로 쪼개라”고 직접 말하는 것도 같은 맥락입니다.[^9]

또 하나 실무에서 자주 보는 패턴이 있습니다.

- buildSrc에 “API(스크립트가 의존하는 타입)”와 “구현(자주 바뀌는 내부 로직)”이 한 덩어리로 들어가 있는 상태
- 그리고 PR마다 buildSrc를 건드리는 문화

이 경우, avoidance가 있더라도 ABI 변화가 잦아져서 “어차피 재컴파일”이 자주 발생합니다. 9.9.3의 incremental compilation은 그 비용을 줄이지만, 비용을 0으로 만들지는 못합니다.

### included build(`build-logic`)로 옮겼을 때 얻는 통제력

included build 방식의 핵심은 “build logic를 별도 빌드로 취급하고, 필요한 것만 포함시킨다”는 점입니다.

- Gradle은 precompiled script plugin을 buildSrc뿐 아니라 included build에서도 권장합니다.[^10]
- buildSrc도 사실 included build처럼 취급되고 build cache 설정을 상속받는다고 명시합니다.[^11]

그러면 buildSrc와 included build가 사실상 비슷해 보이는데, 운영 감각은 다릅니다.

- included build는 이름을 붙여 설계할 수 있습니다(`build-logic`, `build-logic-settings`, `build-logic-android` 같은 식으로).
- Settings 단계에서 “어떤 included build를 언제 로드할지”를 구조적으로 표현할 수 있습니다.
- 나중에 원하면, included build를 사내 Maven repository로 퍼블리시해서 버전 고정까지 할 수 있습니다(이 글에서는 퍼블리시 자체를 구현하진 않지만, 릴리스 이벤트로 다루는 쪽에서 다시 다룹니다).

내 경우 모노레포에서 속도 문제가 커지기 시작하면, buildSrc를 유지하면서 미세 최적화를 반복하기보다 build-logic로 옮기고 “API 표면적을 작게 유지”하는 쪽이 총비용이 낮았습니다.

### “분리 설계”에서 실제로 효과가 나는 기준

Gradle 9.9.3의 개선을 체감하려면, 단순히 buildSrc를 build-logic로 옮기는 것만으로는 부족합니다. “재컴파일이 필요할 때 영향 범위”를 줄이는 구조가 필요합니다.

다음 기준이 실전에서 잘 먹었습니다.

1) build logic를 최소 2계층으로 나눕니다.
   - (안정) API/모델/extension type
   - (변동) 실제 구현, task action, 외부 도구 연동

2) 스크립트가 직접 컴파일 타임에 의존하는 타입(extensions, conventions DSL, typed accessors에 노출되는 것)을 최소화합니다.

3) ABI가 바뀌기 쉬운 것(공개 클래스의 public 프로퍼티/함수 시그니처, inline 함수, public data class의 필드 등)을 “변동 계층”으로 보내지 않습니다.

이걸 지키면 두 가지 효과가 같이 옵니다.

- avoidance가 “재컴파일 자체”를 더 자주 피하게 되고(Gradle 6.8부터의 이야기)
- 재컴파일이 필요한 날은 9.9.3 incremental compilation의 혜택을 크게 받습니다.[^5]

## 캐시 적중률을 숫자로 잡는 법: 콘솔 상태값보다 먼저 봐야 하는 지표

속도를 개선하려면 먼저 “어디가 병목인지”를 숫자로 고정해야 합니다. Kotlin DSL 스크립트 컴파일은 task 실행 로그만 봐서는 놓치기 쉽습니다. 구성 단계에서 벌어지기 때문입니다.

측정 관점은 3겹으로 가져가는 편이 안전합니다.

### 1) task 수준: UP-TO-DATE / FROM-CACHE 비율

빌드 캐시와 incremental build는 Gradle이 가장 기본으로 제공하는 속도 최적화 축입니다. Gradle은 incremental build와 build caching을 주요 최적화 수단으로 설명합니다.[^12]

여기서 첫 번째 지표는 단순합니다.

- 주요 빌드(예: `test`, `assemble`, `publish`)에서 `FROM-CACHE`, `UP-TO-DATE` 비율이 얼마나 되는지
- 특히 build-logic 쪽(`:build-logic:compileKotlin` 같은)의 적중률이 어떤지

다만 이 지표는 Kotlin DSL 스크립트 컴파일 병목을 직접 표현하진 않습니다.

- 스크립트 컴파일은 “task”가 아니라 구성 단계 오버헤드일 수 있습니다.
- 그래서 task 캐시 적중률이 높아도 “build-logic 변경 직후 첫 빌드”는 여전히 느릴 수 있습니다.

### 2) 구성 단계: Kotlin DSL script compilation time

이 지표는 Build Scan이 가장 보기 좋습니다.

Gradle 문서는 Build Scan을 통해 어떤 스크립트가 어디서 apply 됐는지 등을 확인하는 방법을 안내하고, buildSrc 단계가 너무 오래 걸리면 분리하라는 조언까지 같은 페이지에서 합니다.[^9]

Build Scan을 쓰면 내가 보고 싶은 핵심은 대체로 이렇습니다.

- configuration 시간
- 그 중 Kotlin DSL script compilation에 쓰인 시간
- “몇 개의 스크립트가 컴파일됐는지”

이게 바로 9.9.3 incremental compilation이 줄여 주는 비용의 실체입니다.

### 3) 이벤트 기반 지표: build-logic 변경 PR이 만들고 가는 비용

모노레포에서는 평균보다 “최악의 날”이 비용입니다.

- build-logic을 자주 바꾸는 팀은 “build-logic 변경이 들어간 PR”의 CI 시간이 튀는 날이 반복됩니다.
- 개발자 로컬도 마찬가지로, build-logic을 고친 직후에는 전체 팀이 한 번씩 느린 빌드를 겪습니다.

그래서 나는 캐시 적중률을 **cache hit rate** 하나로 단순화하지 않고, build-logic 변경 PR을 별도 이벤트로 집계하는 게 맞다고 봅니다.

- build-logic 변경이 포함된 PR의 p95/p99 CI 시간
- build-logic 변경이 포함된 PR에서 configuration 시간의 증가분

이 지표가 있어야 9.9.3 업그레이드와 구조 개편의 ROI를 설득할 수 있습니다.

## 재현 가능한 벤치마크: Gradle Profiler로 ‘build-logic ABI 변경’ 시나리오 만들기

Gradle은 “한 번 재고 느낌으로 판단”하면 거의 항상 실패합니다. 특히 Kotlin DSL 스크립트 컴파일은 JIT, daemon warm-up, 디스크 캐시, 파일 시스템 상태에 따라 편차가 큽니다.

Gradle 팀이 제공하는 gradle-profiler는 시나리오 기반으로 여러 번 반복 실행해서 벤치마크를 수집하는 도구로 소개되어 있습니다.[^13]

여기서는 “대규모 멀티 프로젝트”를 그대로 재현하지 않고도, 핵심 트리거를 재현하는 최소 셋업을 보여 줍니다.

- included build(`build-logic`)를 둡니다.
- 그 안에서 extension type을 제공하는 플러그인을 만듭니다.
- 메인 빌드의 여러 서브프로젝트가 그 extension을 Kotlin DSL에서 직접 설정합니다.
- extension의 ABI를 바꾸는 변경을 gradle-profiler가 반복 적용합니다.

### 예제 레포 구조

```text
demo/
  settings.gradle.kts
  build.gradle.kts
  gradle.properties
  build-logic/                 # included build
    settings.gradle.kts
    build.gradle.kts
    src/main/kotlin/
      com/acme/buildlogic/ServiceExtension.kt
      com/acme/buildlogic/AcmeServicePlugin.kt
  services/
    service-a/
      build.gradle.kts
      src/main/java/com/acme/a/App.java
    service-b/
      build.gradle.kts
      src/main/java/com/acme/b/App.java
```

### Gradle Wrapper를 9.9.3으로 고정

Gradle 릴리스 페이지 기준으로 9.9.3은 2026-11-27에 릴리스됐고, 9.9.0은 2026-11-06입니다. 9.9.3을 쓰는 이유는 incremental compilation 개선(9.9.0에서 소개된 내용) + 패치 릴리스의 보안/버그 픽스를 같이 가져가기 위해서입니다.[^14]

```bash
./gradlew :wrapper --gradle-version=9.9.3 && ./gradlew :wrapper
```

위 명령은 9.9.3 릴리스 노트의 업그레이드 안내 그대로입니다.[^1]

### `settings.gradle.kts`: included build로 build-logic 포함

```kotlin
pluginManagement {
    includeBuild("build-logic")
    repositories {
        gradlePluginPortal()
        mavenCentral()
    }
}

dependencyResolutionManagement {
    repositories {
        mavenCentral()
    }
}

rootProject.name = "demo"
include("services:service-a", "services:service-b")
```

### `build-logic/build.gradle.kts`: 플러그인 빌드

```kotlin
plugins {
    `kotlin-dsl`
    `java-gradle-plugin`
}

repositories {
    gradlePluginPortal()
    mavenCentral()
}

gradlePlugin {
    plugins {
        register("acmeService") {
            id = "com.acme.service"
            implementationClass = "com.acme.buildlogic.AcmeServicePlugin"
        }
    }
}
```

`kotlin-dsl` 플러그인은 build logic 작성에 필요한 Kotlin/Gradle API 의존성 세팅을 제공합니다. Kotlin DSL 문서에서도 buildSrc / included build / Gradle plugins 범위를 같이 언급합니다.[^4]

### build-logic 플러그인: extension type을 노출

`build-logic/src/main/kotlin/com/acme/buildlogic/ServiceExtension.kt`

```kotlin
package com.acme.buildlogic

import org.gradle.api.model.ObjectFactory
import org.gradle.api.provider.Property
import javax.inject.Inject

abstract class ServiceExtension @Inject constructor(objects: ObjectFactory) {
    /** Kotlin DSL에서 serviceName.set("...") 형태로 쓰기 위해 Property로 둡니다. */
    val serviceName: Property<String> = objects.property(String::class.java)
}
```

`build-logic/src/main/kotlin/com/acme/buildlogic/AcmeServicePlugin.kt`

```kotlin
package com.acme.buildlogic

import org.gradle.api.Plugin
import org.gradle.api.Project

class AcmeServicePlugin : Plugin<Project> {
    override fun apply(target: Project) {
        // extension을 등록하면 Kotlin DSL typed accessor 생성/컴파일 경로에 영향을 줍니다.
        target.extensions.create("service", ServiceExtension::class.java)

        // 단순 예시: extension 값이 비어 있으면 구성 단계에서 실패
        target.afterEvaluate {
            val ext = target.extensions.getByType(ServiceExtension::class.java)
            val name = ext.serviceName.orNull
            require(!name.isNullOrBlank()) {
                "service.serviceName must be set"
            }
        }
    }
}
```

### 메인 빌드 스크립트: extension을 Kotlin DSL에서 직접 설정

`services/service-a/build.gradle.kts`

```kotlin
plugins {
    id("com.acme.service")
    java
}

service {
    serviceName.set("service-a")
}
```

`services/service-b/build.gradle.kts`도 동일하게 작성합니다.

### (중요) 이 예제가 “스크립트 재컴파일”을 유발하는 이유

- `service { ... }` 블록은 Kotlin DSL에서 컴파일되는 코드입니다.
- 그 블록이 컴파일되려면, extension 타입(여기서는 `ServiceExtension`)의 스키마/접근자가 유효해야 합니다.
- included build(build-logic)의 ABI가 바뀌면, Kotlin DSL 스크립트는 다시 컴파일이 필요해질 수 있습니다.

Gradle 릴리스 노트가 말하는 “buildSrc/included build의 signature change 뒤 스크립트 재컴파일”이 정확히 이 상황을 가리킵니다.[^1]

### gradle-profiler 시나리오: ABI 변경을 반복 적용

gradle-profiler는 벤치마크/프로파일링 수집을 자동화하는 도구로 소개됩니다.[^13]

`performance.scenarios` 파일을 루트에 둡니다.

```text
default-scenarios = ["warm", "abiChangeInBuildLogic"]

warm {
  tasks = ["help"]
}

abiChangeInBuildLogic {
  tasks = ["help"]
  # ABI 변화 시뮬레이션: public API(프로퍼티)를 바꾸도록 유도하는 변경을 반복 적용
  apply-abi-change-to = "build-logic/src/main/kotlin/com/acme/buildlogic/ServiceExtension.kt"
}
```

그리고 실행합니다.

```bash
# SDKMAN 등으로 설치했거나, 배포 바이너리를 사용하는 방식으로 gradle-profiler 실행
gradle-profiler --benchmark --project-dir . --scenario-file performance.scenarios abiChangeInBuildLogic
```

예상되는 관찰 포인트는 “help가 빨라졌냐”가 아니라, abiChange 시나리오에서 구성 단계가 차지하는 비중, 그리고 (Build Scan까지 병행하면) Kotlin DSL script compilation time이 줄어드는지입니다.

- `help`는 실행 단계가 거의 없는 편이라 구성 단계의 변화가 눈에 띕니다.
- 실제 서비스 빌드에서는 `test`나 `assemble`이 섞이기 때문에, 스크립트 컴파일 최적화가 전체 시간에서 차지하는 비율이 더 작아질 수 있습니다.

이 차이를 감안하고도 “build-logic 변경 직후 첫 빌드”가 자주 발생하는 팀이라면, 체감이 남습니다.

## buildSrc/Included Build 분리 설계: 65%를 ‘가능한 일’로 만드는 구조

이제부터는 “Gradle이 빨라졌다”가 아니라 “내 레포에서 스크립트 재컴파일이 얼마나 자주/크게 터지느냐”를 제어하는 쪽 이야기입니다.

Gradle이 권장하는 큰 방향은 명확합니다.

- build logic는 included build로 두는 것을 선호합니다.[^8]
- precompiled script plugin은 buildSrc 또는 included build에서 만들 수 있습니다.[^10]

여기서 실무 설계를 조금 더 공격적으로 가져가면, 다음 두 축이 결정적입니다.

### (1) build logic를 “하나의 빌드”로 둘지, “여러 포함 빌드”로 나눌지

included build는 하나만 둘 필요가 없습니다.

- `build-logic-core`
- `build-logic-android`
- `build-logic-kotlin`
- `build-logic-settings`

처럼 나누면, 특정 영역의 ABI 변경이 전체 스크립트 클래스패스에 전염되는 범위를 줄일 수 있습니다.

여기서 trade-off도 분명합니다.

- included build가 많아지면 settings 구성과 플러그인 관리가 복잡해집니다.
- `pluginManagement`에서 여러 build를 include 하면, “초기화/플러그인 해석” 비용이 늘 수 있습니다.

그럼에도 모노레포에서 build logic 팀이 따로 있고, 변경이 잦다면 “전염 범위 감소”가 더 이득인 경우가 많았습니다.

### (2) ABI가 바뀌는 면적을 줄이는 설계: extension/type 노출 최소화

스크립트 재컴파일은 결국 ABI 변화에 반응합니다(avoidance가 ABI 기준으로 동작한다는 점은 Gradle 6.8에서 이미 설명했습니다).[^5]

그래서 build-logic가 제공하는 API를 다음처럼 설계하면 재컴파일 빈도를 줄일 수 있습니다.

- Kotlin DSL에서 직접 다루는 extension type은 최소화
- extension에 public 프로퍼티를 마구 추가하지 않기
- “자주 바뀌는 로직”은 extension이 아니라 task implementation 내부로 숨기기

9.9.3 incremental compilation은 재컴파일 비용을 줄여 주지만, ABI가 매일 바뀌는 구조를 정당화하진 못합니다.

### (3) script compilation avoidance의 리스크를 감수하는 방식

Kotlin DSL 문서에는 “script compilation avoidance는 알려진 이슈가 있고, 문제가 있으면 시스템 프로퍼티로 끌 수 있다”는 문장이 있습니다.[^4]

```text
-Dorg.gradle.kotlin.dsl.scriptCompilationAvoidance=false
```

운영 관점에서는 이 문장이 의미하는 바가 큽니다.

- avoidance는 빠르게 만들지만, 예외 상황(버그/호환 이슈)에 대한 플랜 B가 필요합니다.
- CI에서 특정 조건에서만 재현되는 문제라면, “일시적으로 끄고 원인 파악”하는 루트가 열려 있어야 합니다.

incremental compilation은 이 토글과 성격이 다릅니다. 재컴파일을 완전히 피하진 못해도, 피할 수 없는 재컴파일의 비용을 낮춥니다. 그래서 둘 중 하나만 선택하기보다는, 구조적으로 ABI 변화 빈도를 낮추고(avoidance 효율을 높임), 그 다음 incremental compilation으로 최악의 날 비용을 깎는 조합이 자연스럽습니다.

## 모노레포에서 스크립트 변경을 **릴리스 이벤트**로 다루는 방법

모노레포가 커질수록 build logic 변경은 “코드 변경”이 아니라 “플랫폼 변경”에 가깝습니다. 스크립트 재컴파일이 팀 전체에 비용을 전파하기 때문입니다.

Gradle 9.9.3의 개선은 이 이벤트의 비용을 낮춥니다. 하지만 이벤트를 관리하지 않으면 여전히 손실이 큽니다.

여기서는 “기술”이 아니라 “운영 프로토콜”에 가까운 방법을 씁니다.

### 1) build-logic 변경 PR을 별도 라벨/체크로 분리

개발 프로세스에서 아래 조건을 만족하는 PR을 build-logic 변경으로 분리합니다.

- `buildSrc/**` 또는 `build-logic/**` 변경
- `settings.gradle(.kts)`에서 `includeBuild(...)` 변경
- precompiled script plugin 파일 변경

이 라벨이 있으면 다음이 가능해집니다.

- CI에서 해당 PR만 별도 벤치마크(gradle-profiler 시나리오) 돌리기
- 구성 단계 시간/스크립트 컴파일 시간의 회귀(regression) 감지

### 2) ABI 변경을 “명시적 승인”으로 바꾸기

build logic가 제공하는 public API(extensions, DSL, 공개 타입)의 변경은, 팀의 빌드 캐시 적중률과 개발자 대기시간을 같이 건드립니다.

그래서 나는 다음 둘 중 하나로 관리합니다.

- build-logic API를 사실상 “SemVer”처럼 취급(큰 변경은 묶어서, 작은 변경은 피하기)
- 또는 build-logic를 사내 플러그인으로 퍼블리시하고, 메인 빌드는 “버전 업”을 통해서만 받아들이게 만들기

후자는 구조가 더 크지만 효과도 큽니다.

- 소스 included build는 개발 편의용
- CI/메인라인은 “버전 고정된 바이너리 플러그인”을 사용

이렇게 하면 build-logic 변경이 전 레포의 스크립트 재컴파일을 강제로 트리거하지 않습니다. 대신 “업그레이드 PR”에서만 이벤트가 발생합니다.

Gradle 문서가 build logic의 선호 위치를 included build로 두라고 한 것은, 이런 운영 방식으로 확장하기 쉽기 때문이라고 봅니다.[^8]

### 3) ‘스크립트 변경이 잦은 팀’에서만 9.9.3이 크게 체감되는 이유

Gradle 릴리스 노트가 말한 “스크립트를 거의 재컴파일하지 않는 빌드는 변화가 없다”는 문장을 운영 언어로 바꾸면 이렇습니다.[^1]

- build-logic를 거의 안 건드리는 팀은, 이 개선이 실사용에서 노출될 빈도가 낮습니다.
- build-logic를 매주/매일 건드리는 팀은, 이 개선이 “팀 전체가 주기적으로 겪는 느린 첫 빌드”를 줄여 줍니다.

그래서 모노레포에서는 “build-logic을 고치는 일” 자체를 줄이거나, 고치더라도 ABI 변화가 없게 만드는 프로토콜이 중요합니다. 9.9.3은 그 다음 단계에서 최악의 날 비용을 줄여 줍니다.

## 함정과 한계: 빨라지지 않는 케이스가 더 흔할 수도 있다

Gradle 9.9.3 Kotlin DSL incremental compilation은 만능이 아닙니다. 오히려 “빨라지지 않는 케이스”를 먼저 정리해야 팀이 실망하지 않습니다.

### 1) build logic를 거의 안 바꾸는 레포

릴리스 노트 그대로입니다.

- 스크립트를 거의 재컴파일하지 않으면 변화가 없습니다.[^1]

빌드 시간이 느린 원인이 test 실행, Kotlin/JVM 컴파일, annotation processing, container image build 같은 실행 단계에 있다면, 이번 개선은 주변부입니다.

### 2) 재컴파일이 아니라 “캐시가 다 비는 날”이 문제인 팀

CI가 매번 ephemeral runner로 돌고, Gradle User Home 캐시를 재사용하지 못하면, Kotlin DSL incremental compilation이 도와줄 수 있는 구간이 줄어듭니다.

- incremental compilation은 기본적으로 이전 컴파일 산출물과 상태를 재사용할 여지가 있어야 합니다.
- 매번 완전 초기 상태라면, “incremental”이 개입할 공간이 줄어듭니다.

이 경우는 먼저 “캐시/daemon/파일 시스템 워칭” 같은 기본 인프라부터 손봐야 합니다.

### 3) script compilation avoidance를 꺼야 하는 프로젝트

앞에서 언급했듯 Kotlin DSL 문서에는 avoidance의 known issue가 있고, 필요하면 끌 수 있다고 쓰여 있습니다.[^4]

avoidance를 끄는 상황은 보통 “정확성/호환성 이슈”가 있다는 뜻입니다. 이 경우에는 재컴파일 이벤트가 더 잦아질 수 있고, incremental compilation의 효과가 상대적으로 더 중요해질 수도 있습니다. 반대로, 프로젝트가 avoidance에 의존해 겨우 버티는 구조라면 ABI 변화 면적부터 먼저 줄이는 게 안전합니다.

## 도입 판단 기준: 팀에서 바로 계산할 수 있는 공식

내가 팀에서 의사결정할 때는 아래 항목을 숫자로 바꿔서 봅니다.

1) build-logic 변경이 들어간 PR 비율(주/월)
2) build-logic 변경 PR에서 configuration 시간이 평소 대비 얼마나 늘어나는지(Build Scan 기반)
3) “build-logic 변경 직후 첫 빌드”를 팀이 하루에 몇 번 겪는지(대략치라도)
4) 그 느린 빌드가 개발자 대기시간/CI runner 비용으로 얼마를 태우는지

이 네 가지 중 1)과 2)가 이미 높게 나오면, Gradle 9.9.3 업그레이드는 꽤 저렴한 이득입니다. 업그레이드 자체는 wrapper 업데이트로 끝나고, 릴리스 노트에서도 업그레이드를 권장합니다.[^1]

다만 3)과 4)까지 크게 만들고 싶다면, 결국 구조 개편(분리 설계)과 운영(릴리스 이벤트화)이 따라와야 합니다.

- 구조 개편은 “ABI 변화 면적”을 줄여서 재컴파일 빈도를 낮춥니다.
- Gradle 9.9.3은 “재컴파일이 필요한 날의 비용”을 줄입니다.

둘 중 하나만 해서는 체감이 반쪽입니다. 모노레포 규모에서 이 문제를 비용으로 보는 팀이라면, included build 기반 build-logic로 옮기고, ABI 변화와 스크립트 재컴파일을 릴리스 이벤트로 다루는 쪽이 일관된 해법입니다.

## 참고 자료

- [Gradle 9.9.3 Release Notes](https://docs.gradle.org/9.9.3/release-notes.html)
- [Gradle Releases: 9.9.3 / 9.9.0 릴리스 일자](https://gradle.org/releases/)
- [Gradle 9.9.0 Release Notes](https://docs.gradle.org/9.9.0/release-notes.html)
- [Gradle Kotlin DSL Primer](https://docs.gradle.org/current/userguide/kotlin_dsl.html)
- [Best Practices for Structuring Builds](https://docs.gradle.org/current/userguide/best_practices_structuring_builds.html)
- [Pre-compiled Script Plugins](https://docs.gradle.org/current/userguide/implementing_gradle_plugins_precompiled.html)
- [Build Cache](https://docs.gradle.org/current/userguide/build_cache.html)
- [Build Scan / build inspection](https://docs.gradle.org/current/userguide/inspect.html)
- [Gradle incremental build (User Manual)](https://docs.gradle.org/current/userguide/incremental_builds.html)
- [Gradle Profiler (GitHub)](https://github.com/gradle/gradle-profiler)
- [Kotlin Build Tools API](https://kotlinlang.org/docs/build-tools-api.html)
- [What’s new in Kotlin 2.4.0 (Build Tools API 개선 언급)](https://kotlinlang.org/docs/whatsnew24.html)

[^1]: <https://docs.gradle.org/9.9.3/release-notes.html>
[^2]: <https://chromium.googlesource.com/external/github.com/gradle/gradle/%2B/b8a8d9fff045fdc08aa9028ae6910e0b14d32f71/platforms/documentation/docs/src/docs/userguide/reference/dsl-apis/kotlin_dsl.adoc>
[^3]: <https://docs.gradle.org/current/userguide/intro_multi_project_builds.html>
[^4]: <https://docs.gradle.org/current/userguide/kotlin_dsl.html>
[^5]: <https://docs.gradle.org/6.8/release-notes.html>
[^6]: <https://kotlinlang.org/docs/build-tools-api.html>
[^7]: <https://kotlinlang.org/docs/whatsnew24.html>
[^8]: <https://docs.gradle.org/current/userguide/best_practices_structuring_builds.html>
[^9]: <https://docs.gradle.org/current/userguide/inspect.html>
[^10]: <https://docs.gradle.org/current/userguide/implementing_gradle_plugins_precompiled.html>
[^11]: <https://docs.gradle.org/current/userguide/build_cache.html>
[^12]: <https://docs.gradle.org/current/userguide/gradle_optimizations.html>
[^13]: <https://github.com/gradle/gradle-profiler>
[^14]: <https://gradle.org/releases/>

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
