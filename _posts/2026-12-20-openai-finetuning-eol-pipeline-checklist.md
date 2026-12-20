---
title: "OpenAI self-serve fine-tuning 종료 이후 대체 파이프라인 체크리스트"
description: "self-serve fine-tuning 종료로 /v1/fine_tuning 일부가 410이 된 뒤, 운영 가능한 학습·평가·배포 경로를 재구성할 때 필요한 설계 포인트를 정리합니다."
date: 2026-12-20 10:36:40 +0900
categories: ["AI", "OpenAI"]
tags: ["openai-api", "fine-tuning", "mlops", "evaluation", "governance"]
render_with_liquid: false
---

## 종료가 의미하는 것: “학습이 막혔다”가 아니라 “운영 경로가 끊겼다”

2026년 12월 15일(UTC 기준, 한국 시간으로도 12월 15일)에 OpenAI의 self-serve fine-tuning API와 대시보드의 Fine-tuning 탭이 종료됐습니다. OpenAI 문서에는 이 변경이 원래 계획된 2027년 1월 6일 컷오프보다 앞당겨졌다고 명시돼 있습니다.[^1]

이 종료를 “이제 fine-tuning을 못 한다”로만 이해하면, 실제 운영 이슈(장애/감사/권한/재현성)에서 더 큰 비용을 치릅니다. 핵심은 다음 세 가지가 한꺼번에 바뀌었다는 점입니다.

- **training plane이 사라졌다**: 더 이상 job을 만들 수도, 과거 job history를 조회할 수도 없습니다.[^2]
- control plane의 일부가 끊겼다: `/v1/fine_tuning` 아래 여러 엔드포인트가 HTTP 410을 반환합니다(의미: “Gone”, 복구를 전제로 하지 않는 종료).[^1]
- inference plane은 즉시 끊기지 않았다: 기존에 만들어진 fine-tuned model은 base model shutdown까지 inference로 계속 쓸 수 있습니다.[^3]

문서가 구체적으로 드는 예시는 강력합니다. `gpt-4.1-2025-04-14`, `gpt-4.1-mini-2025-04-14`의 fine-tuned 버전은 2027년 1월 14일에 shutdown 된다고 적혀 있습니다. 즉, 종료 이후에도 inference “유효기간”이 남아 있을 수 있습니다.[^3]

여기서부터가 실무 관점입니다. 앞으로 필요한 것은 대체 학습 자체가 아니라, **학습/평가/배포를 관통하는 운영 가능한 경로**입니다.

## 남은 기간(inference)을 “임시 버퍼”로 관리하는 방법

fine-tuned model이 남아 있다는 건, 마이그레이션의 완충 장치가 있다는 뜻입니다. 문제는 이 완충 장치를 아무렇게나 쓰면, 기한이 끝날 때 한 번에 터집니다.

OpenAI는 “기존 fine-tuned model은 base model shutdown까지 inference 가능”이라고 명시합니다.[^3] 또한 fine-tuned model은 base model과 동일한 shutdown 스케줄을 따른다고 deprecations 페이지에 적혀 있습니다.[^4]

운영 체크리스트는 다음 순서로 가는 게 안전합니다.

### 1) 인벤토리: 지금 호출 가능한 ft 모델 ID를 “프로젝트 기준”으로 고정

job history가 끊겼기 때문에, 이제 “어떤 job에서 나온 모델인지”는 OpenAI 쪽에서 추적하기 더 어렵습니다. 대신 OpenAI는 `GET /v1/models`로 프로젝트가 접근 가능한 fine-tuned model을 찾으라고 안내합니다.[^2]

- 프로젝트 단위로 `GET /v1/models` 결과를 스냅샷으로 저장합니다.
- 스냅샷에는 최소한 `model_id`, 수집 시각, 호출하는 서비스/환경(prod/stage), 소유 프로젝트를 넣습니다.
- ft 모델이 실제로 어느 서비스에 박혀 있는지(하드코딩/DB/feature flag) “역인덱스”를 만듭니다.

이 과정이 끝나야 “남은 기간”을 계산할 수 있습니다.

### 2) “남은 기간”은 달력이 아니라 리스크 버짓이다

남은 기간을 계산할 때 달력만 보면 실패합니다. 실제로는 다음 변수를 동시에 봐야 합니다.

- base model shutdown date(고정): OpenAI deprecations 문서 기준.[^4]
- 대체 파이프라인 lead time(변동): 데이터 정리 + 라벨링 + 학습 + eval + 배포 + 롤백 계획.
- 사고 비용(서비스별): 지원 챗봇/보안 분류/의료/금융 같이 결과 검증 비용이 큰 도메인일수록 더 앞당겨야 합니다.

내 경우에는 “남은 기간”을 두 구간으로 나눕니다.

- Freeze 구간: ft 모델 프롬프트/시스템 메시지/툴 스키마 변경을 최소화하고, evaluation 기준을 고정합니다.
- Parallel-run 구간: 새 경로(외부 학습 또는 아예 다른 접근: RAG/규칙/툴 기반)와 ft 모델을 동시에 운영하며, 트래픽을 점진적으로 이동합니다.

이때 비용 최적화는 프롬프트 캐싱이 즉효입니다. 같은 요청 패턴이 많은 서비스라면 caching을 먼저 걸어서 “남은 기간”에 드는 비용을 줄이고, 그 시간을 마이그레이션에 씁니다. 이 블로그의 [프롬프트 캐싱으로 LLM 비용 50~90% 줄이기](https://daewooki.github.io/posts/llm-5090-2026-6-openaianthropic-2/), [프롬프트 캐싱으로 LLM 비용 10배 줄이기](https://daewooki.github.io/posts/llm-10-2026-7-openaianthropic-2/)는 이 구간에서 바로 연결됩니다.

### 3) “종료 알림”을 사람에게 보내지 말고 CI로 끌고 와야 한다

OpenAI deprecations 페이지는 모델 lifecycle을 Active/Deprecated/Shutdown으로 정의하고, fine-tuned model은 base model ID 기준으로 확인하라고 안내합니다.[^4]

현업에서는 다음이 필요합니다.

- 서비스가 사용하는 모델 ID 목록을 정적 분석(설정 파일, feature flag, 환경 변수, DB)으로 수집
- nightly CI에서 deprecations 페이지를 크롤링/파싱하거나, 내부적으로 shutdown date 테이블을 유지
- shutdown date 60/30/14/7일 전에 각각 다른 강도의 알림과 변경 동결 정책 적용

사람이 문서를 보고 “아 맞다” 할 때는 이미 늦습니다.

## /v1/fine_tuning 410 이후 실제로 끊기는 엔드포인트와 영향

OpenAI 문서에는 `/v1/fine_tuning` 하위에서 HTTP 410을 반환하는 엔드포인트 목록이 표로 정리돼 있습니다.[^1]

정리하면 다음 네 묶음이 끊깁니다.

### 1) `/jobs` 및 하위 경로

- 더 이상 job 생성 불가
- 과거 job 조회 불가
- job ID로 events/checkpoints를 나열 불가[^1]

영향은 단순합니다. “어떤 데이터로 학습했고, 어떤 하이퍼파라미터였고, 학습 중 지표가 어땠는지”를 OpenAI control plane에서 재구성할 수 없습니다. 그동안 job history를 감사/재현성의 근거로 삼고 있었다면, 이제 근거가 사라집니다.

### 2) `/checkpoints/{fine_tuned_model_checkpoint}/permissions` 및 하위 경로

기존 checkpoint permissions 자체는 바뀌지 않았다고 문서에 적혀 있습니다. 다만 API로는 더 이상 list/grant/revoke를 못 합니다.[^3]

권한 설계 관점에서 중요한 건 두 가지입니다.

- “권한 상태를 코드로 관리”하던 방식이 깨집니다.
- 권한 회수(revoke)가 필요하면 Support 티켓 프로세스가 개입합니다(조직 ID, checkpoint model ID, owning project ID, 접근을 잃을 프로젝트 ID를 제출).[^1]

즉, 배포 자동화 수준이 한 단계 내려갑니다. 보안팀/감사팀은 이 변화를 싫어합니다. 그래서 외부 파이프라인에서는 권한 모델을 더 강하게 가져가야 합니다(뒤에서 감사 로그/데이터 접근 제어로 연결).

### 3) `/alpha/graders/run`, `/alpha/graders/validate`

standalone fine-tuning graders를 실행/검증하는 경로가 막힙니다.[^1]

평가가 “모델 외부”로 빠지는 계기입니다. 좋은 소식도 있는데, 평가를 외부로 빼면 특정 벤더의 grader 정책 변화에 덜 휘둘립니다. 대신 평가 체계(데이터셋, rubric, grader 모델, 버전)가 내부 자산이 됩니다.

### 4) `/model_limits`

훈련 제한(예: 토큰/데이터/동시 job 같은 제한)을 API로 조회할 수 없습니다.[^1]

이건 당장 체감이 적어 보이지만, “capacity planning을 API 호출로 자동화”하던 팀이면 파이프라인이 깨집니다.

## 권한 모델 변화: job history/체크포인트가 ‘권리’에서 ‘부채’로 바뀐다

종료 이후 가장 위험한 착각은 “어차피 inference는 되니까 나중에 정리하자”입니다.

- job history가 없으면, 누가 어떤 데이터로 만들었는지 증명하기가 어려워집니다.[^2]
- checkpoint 접근 권한을 자동으로 회수할 수 없으면, 프로젝트/팀 개편 시 보안 이슈가 늦게 터집니다.[^1]

나는 이를 운영 용어로 이렇게 정리합니다.

- fine-tuned model은 “성능 자산”이지만
- job history 부재와 권한 자동화 부재는 “감사 부채”입니다.

결국 대체 파이프라인은 성능만 따라가면 실패하고, 감사 부채까지 같이 갚아야 성공합니다.

## 외부 파이프라인으로 옮길 때 필요한 구성요소: 학습보다 ‘운영성’이 핵심

self-serve fine-tuning을 대체하는 설계에서 흔한 오해는 “SFT 코드만 있으면 된다”입니다. 실제로는 다음 6개가 최소 단위입니다.

1) Dataset versioning: 학습/검증/평가 데이터의 스냅샷과 라인리지
2) Training orchestration: 재현 가능한 런타임, 하이퍼파라미터, 실패 시 재시도 규칙
3) Experiment tracking: metrics/params/artifacts를 한 곳에
4) Evaluation harness: 오프라인 eval + 온라인 모니터링 연결
5) Model registry: 배포 가능한 단위로 버전/승인/롤백
6) Audit log: 누가 무엇을 학습/배포/승인했는지에 대한 이벤트 로그

여기서 (3)(5)는 MLflow로 빠르게 현실화할 수 있습니다. MLflow Model Registry는 lineage/버전/태그를 제공하고, 승인 상태 같은 메타데이터를 붙일 수 있습니다.[^5]

학습 프레임워크는 무엇을 써도 되지만, QLoRA 같은 방법을 쓰면 자원 압박을 낮출 수 있습니다. QLoRA는 4-bit quantized base model을 고정하고 LoRA adapter만 학습하는 접근으로 정리돼 있습니다.[^6]

## 데이터/감사 로그 설계: 재학습 파이프라인을 떠받치는 ‘증거’ 만들기

OpenAI 쪽 job history가 사라진 지금, 내부 감사 로그가 없으면 다음 질문에 답을 못 합니다.

- 이 모델은 어떤 데이터에서 왔나
- 누가 언제 어떤 코드/파라미터로 학습했나
- 평가를 통과했나(누가 승인했나)
- 배포 후에 어떤 입력이 들어왔고 어떤 출력이 나갔나(샘플링이라도)

감사 로그는 “모든 프롬프트/출력을 저장”하자는 얘기가 아닙니다. 비용과 개인정보 이슈로 망합니다. 대신 나는 두 레이어로 나눕니다.

- Evidence log(필수): 학습/평가/배포 이벤트의 불변 기록
- Runtime trace(선택): 온라인 요청/응답은 샘플링 + 해시 + 민감정보 마스킹

### Evidence log에 반드시 들어갈 필드

- `event_type`: TRAIN_STARTED, TRAIN_COMPLETED, EVAL_COMPLETED, DEPLOYED, ROLLBACK
- `actor`: 사람/서비스 계정
- `code_ref`: git commit SHA, docker image digest
- `data_ref`: 데이터셋 스냅샷 ID(예: S3 prefix + manifest hash)
- `model_ref`: model registry URI(예: `models:/support-assistant/12` 같은 형태)
- `metrics`: JSON (정규화된 상위 지표만)

### Postgres 스키마 예시

```sql
CREATE TABLE ml_evidence_log (
  id               bigserial PRIMARY KEY,
  ts               timestamptz NOT NULL DEFAULT now(),
  env              text NOT NULL,                -- prod/stage/dev
  service          text NOT NULL,                -- which service triggered it
  event_type       text NOT NULL,
  actor            text NOT NULL,
  request_id       text NULL,                    -- correlate with CI/job
  code_ref         text NOT NULL,                -- git sha or image digest
  data_ref         text NOT NULL,                -- dataset snapshot id
  model_ref        text NOT NULL,                -- registry uri
  base_model       text NULL,                    -- optional: underlying base
  metrics          jsonb NOT NULL DEFAULT '{}'::jsonb,
  notes            text NULL
);

CREATE INDEX ON ml_evidence_log (ts DESC);
CREATE INDEX ON ml_evidence_log (event_type, ts DESC);
CREATE INDEX ON ml_evidence_log (model_ref);
```

이 테이블은 “나중에 데이터 레이크로 옮길 것”을 전제로 해도 됩니다. 중요한 건, 이벤트가 발생한 시점에 **불변으로 남는 1차 기록**이 있다는 점입니다.

## 실제 대체 파이프라인 예시: QLoRA + MLflow + vLLM로 SFT/평가/서빙 묶기

여기서부터는 “돌아가는 수준”으로 적습니다. 목표는 OpenAI self-serve fine-tuning을 그대로 복제하는 게 아니라, self-serve가 제공하던 운영 단위를 외부에서 다시 만드는 것입니다.

- 학습: Transformers + PEFT (QLoRA)
- 추적/레지스트리: MLflow Tracking + Model Registry[^7]
- 서빙: vLLM의 OpenAI-compatible server로 `/v1/chat/completions` 인터페이스 제공[^8]

### 0) 실행 환경

- Ubuntu 22.04 기준
- NVIDIA GPU 1장(8GB 이상이면 0.6B급은 현실적으로 가능)
- Python 3.11

아래 의존성은 “최신”을 따라가면 자주 깨집니다. 그래서 팀에서는 requirements를 lockfile로 고정하고, 학습 컨테이너 이미지를 digest로 박아둡니다.

```bash
python -m venv .venv
source .venv/bin/activate

pip install -U pip
pip install \
  torch \
  transformers \
  datasets \
  accelerate \
  bitsandbytes \
  peft \
  evaluate \
  rouge_score \
  mlflow \
  fastapi uvicorn \
  psycopg[binary] \
  openai
```

### 1) MLflow Tracking/Registry를 “로컬 toy”가 아니라 서비스로 띄우기

학습을 외부로 옮기면서 가장 먼저 필요한 게 artifact 저장소와 DB-backed backend store입니다. MLflow 문서도 Model Registry를 쓰려면 Postgres 같은 DB-backed store가 필요하다고 설명합니다.[^7]

docker-compose 예시입니다.

```yaml
# docker-compose.yml
services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_USER: mlflow
      POSTGRES_PASSWORD: mlflow
      POSTGRES_DB: mlflow
    ports:
      - "5432:5432"

  mlflow:
    image: ghcr.io/mlflow/mlflow:v2.16.2
    command: >
      mlflow server
      --host 0.0.0.0
      --port 5000
      --backend-store-uri postgresql://mlflow:mlflow@postgres:5432/mlflow
      --artifacts-destination /mlartifacts
    ports:
      - "5000:5000"
    volumes:
      - ./mlartifacts:/mlartifacts
    depends_on:
      - postgres
```

```bash
docker compose up -d
export MLFLOW_TRACKING_URI=http://localhost:5000
```

artifact를 S3/Blob로 붙이는 게 더 현실적이지만, 글의 목적은 “운영 단위가 어떻게 바뀌는지”이므로 여기서는 생략합니다.

### 2) 데이터셋: Dolly 같은 공개 instruction 데이터를 ‘현실적인 형태’로 정규화

fine-tuning의 핵심은 JSONL 형식이 아니라, 내부 기준으로 정규화된 레코드 스키마입니다.

- `instruction`
- `input`
- `output`
- `source` (어디서 왔는지)
- `pii_risk` (규칙 기반이라도)

여기서는 실행 가능성을 위해 Dolly 계열 데이터셋을 가져오고(네트워크 필요), validation split을 만들어 쓰겠습니다.

### 3) 학습 코드(train_qlora.py)

Hugging Face 문서에는 4-bit quantized model에 LoRA adapter를 붙여 학습하는 흐름이 정리돼 있습니다.[^9]

아래 코드는 다음을 합니다.

- base model: `Qwen/Qwen3-0.6B` (예시)
- QLoRA(4-bit + LoRA)
- Dolly 데이터셋 일부를 instruction 포맷으로 정리
- 학습 후 adapter merge(배포를 위해)
- MLflow에 params/metrics/artifacts 로깅 후 registry에 등록

```python
# train_qlora.py
import os
import json
import argparse
import mlflow
import torch

from datasets import load_dataset
from transformers import (
    AutoTokenizer,
    AutoModelForCausalLM,
    BitsAndBytesConfig,
    TrainingArguments,
    Trainer,
    DataCollatorForLanguageModeling,
)
from peft import LoraConfig
import evaluate

def format_example(ex):
    # Dolly 계열 레코드를 instruction-style prompt로 합칩니다.
    # 실제 서비스에서는 system policy, tool schema까지 포함한 prompt template을 별도로 버전 관리합니다.
    inst = (ex.get("instruction") or "").strip()
    inp = (ex.get("context") or ex.get("input") or "").strip()
    out = (ex.get("response") or ex.get("output") or "").strip()

    prompt = "### Instruction\n" + inst + "\n\n"
    if inp:
        prompt += "### Input\n" + inp + "\n\n"
    prompt += "### Response\n"

    full = prompt + out
    return {"prompt": prompt, "full": full, "reference": out}

def tokenize(batch, tokenizer, max_len):
    toks = tokenizer(
        batch["full"],
        truncation=True,
        max_length=max_len,
        padding="max_length",
    )
    toks["labels"] = toks["input_ids"].copy()
    return toks

def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("--experiment", default="qlora-migration")
    ap.add_argument("--run_name", default="qwen3-0.6b-dolly")
    ap.add_argument("--base_model", default="Qwen/Qwen3-0.6B")
    ap.add_argument("--dataset", default="databricks/databricks-dolly-15k")
    ap.add_argument("--train_size", type=int, default=2000)
    ap.add_argument("--eval_size", type=int, default=200)
    ap.add_argument("--max_len", type=int, default=512)
    ap.add_argument("--output_dir", default="./out/qwen3-dolly-qlora")
    args = ap.parse_args()

    os.makedirs(args.output_dir, exist_ok=True)

    mlflow.set_experiment(args.experiment)

    rouge = evaluate.load("rouge")

    with mlflow.start_run(run_name=args.run_name):
        mlflow.log_params({
            "base_model": args.base_model,
            "dataset": args.dataset,
            "train_size": args.train_size,
            "eval_size": args.eval_size,
            "max_len": args.max_len,
            "method": "QLoRA",
        })

        raw = load_dataset(args.dataset)
        # dolly-15k는 보통 train split 하나만 있습니다.
        data = raw["train"].shuffle(seed=42)

        data = data.select(range(args.train_size + args.eval_size))
        mapped = data.map(format_example)
        train_ds = mapped.select(range(args.train_size))
        eval_ds = mapped.select(range(args.train_size, args.train_size + args.eval_size))

        tokenizer = AutoTokenizer.from_pretrained(args.base_model, use_fast=True)
        if tokenizer.pad_token is None:
            tokenizer.pad_token = tokenizer.eos_token

        qconf = BitsAndBytesConfig(
            load_in_4bit=True,
            bnb_4bit_quant_type="nf4",
            bnb_4bit_compute_dtype=torch.bfloat16,
        )

        model = AutoModelForCausalLM.from_pretrained(
            args.base_model,
            quantization_config=qconf,
            device_map="auto",
        )

        lora = LoraConfig(
            r=16,
            lora_alpha=32,
            target_modules="all-linear",
            task_type="CAUSAL_LM",
        )
        model.add_adapter(lora)

        train_tok = train_ds.map(lambda b: tokenize(b, tokenizer, args.max_len), batched=True, remove_columns=train_ds.column_names)
        eval_tok = eval_ds.map(lambda b: tokenize(b, tokenizer, args.max_len), batched=True, remove_columns=eval_ds.column_names)

        targs = TrainingArguments(
            output_dir=args.output_dir,
            per_device_train_batch_size=2,
            per_device_eval_batch_size=2,
            gradient_accumulation_steps=8,
            learning_rate=2e-4,
            num_train_epochs=1,
            logging_steps=10,
            eval_strategy="steps",
            eval_steps=50,
            save_steps=50,
            bf16=True,
            report_to=[],
        )

        collator = DataCollatorForLanguageModeling(tokenizer=tokenizer, mlm=False)

        trainer = Trainer(
            model=model,
            args=targs,
            data_collator=collator,
            train_dataset=train_tok,
            eval_dataset=eval_tok,
        )

        trainer.train()

        # 간단 eval: reference와 generated를 rouge로 비교
        # (실제 서비스에서는 task-specific eval + human eval 샘플링이 필요합니다.)
        model.eval()
        gen_texts = []
        ref_texts = []

        for i in range(min(50, len(eval_ds))):
            ex = eval_ds[i]
            inputs = tokenizer(ex["prompt"], return_tensors="pt").to(model.device)
            with torch.no_grad():
                out = model.generate(
                    **inputs,
                    max_new_tokens=128,
                    do_sample=False,
                )
            gen = tokenizer.decode(out[0], skip_special_tokens=True)
            # prompt 이후만 잘라내는 간단 처리(템플릿을 더 엄격히 다뤄야 합니다)
            gen_after = gen.split("### Response")[-1].strip()
            gen_texts.append(gen_after)
            ref_texts.append(ex["reference"])

        scores = rouge.compute(predictions=gen_texts, references=ref_texts, rouge_types=["rougeL"])
        mlflow.log_metrics({"rougeL": float(scores["rougeL"])})

        # 배포를 위해 adapter를 merge한 full model을 저장
        merged = model.merge_and_unload()
        merged_dir = os.path.join(args.output_dir, "merged")
        os.makedirs(merged_dir, exist_ok=True)
        merged.save_pretrained(merged_dir)
        tokenizer.save_pretrained(merged_dir)

        # artifact로 저장
        mlflow.log_artifacts(merged_dir, artifact_path="merged_model")

        # registry 등록: 여기서는 간단히 모델 디렉토리를 artifact로만 남기지만,
        # 팀에서는 model signature, input example, 평가 리포트를 같이 강제합니다.
        mlflow.set_tag("registry_candidate", "true")

        with open(os.path.join(args.output_dir, "run_summary.json"), "w") as f:
            json.dump({"rougeL": scores["rougeL"], "base_model": args.base_model}, f)
        mlflow.log_artifact(os.path.join(args.output_dir, "run_summary.json"), artifact_path="reports")

if __name__ == "__main__":
    main()
```

실행:

```bash
export MLFLOW_TRACKING_URI=http://localhost:5000
python train_qlora.py --output_dir ./out/qwen3-dolly-qlora
```

예상 출력(형태 예시):

```text
Step    Training Loss
50      1.42
100     1.31
...
rougeL: 0.21
```

ROUGE 하나로 품질을 판단하는 건 위험하지만, “대체 파이프라인이 end-to-end로 흐른다”를 검증하는 목적에는 충분합니다.

### 4) 서빙: vLLM로 OpenAI-compatible endpoint 만들기

vLLM은 OpenAI-compatible server를 제공하며 `/v1/chat/completions`를 포함한 여러 엔드포인트를 구현합니다.[^8]

학습 결과로 저장된 `merged` 디렉토리를 vLLM로 서빙합니다.

```bash
pip install vllm

vllm serve ./out/qwen3-dolly-qlora/merged \
  --api-key local-token \
  --dtype auto \
  --port 8000
```

테스트 클라이언트는 OpenAI Python SDK를 그대로 씁니다. vLLM 문서가 같은 방식을 예시로 듭니다.[^8]

```python
from openai import OpenAI

client = OpenAI(base_url="http://localhost:8000/v1", api_key="local-token")

resp = client.chat.completions.create(
    model="./out/qwen3-dolly-qlora/merged",
    messages=[{"role": "user", "content": "요약해줘: 운영 가능한 파이프라인의 핵심"}],
)
print(resp.choices[0].message["content"])
```

이 시점에서 얻는 운영적 이득은 큽니다.

- 애플리케이션은 `/v1/chat/completions` 형태를 유지할 수 있습니다.
- 모델 공급자를 OpenAI에서 vLLM로 바꿔도 클라이언트 코드 변경량을 줄일 수 있습니다.

## OpenAI inference(남은 기간)와 자체 서빙을 한 경로로 묶는 게이트웨이

종료 직후 가장 실용적인 운영 전략은 “한 번에 갈아타기”가 아니라, 게이트웨이로 교체 비용을 분리하는 것입니다.

- upstream A: OpenAI의 기존 fine-tuned model(남은 기간 동안)
- upstream B: vLLM 자체 서빙 모델(새 파이프라인)

게이트웨이의 책임은 단순해야 합니다.

- 라우팅(percentage rollout)
- request/response 샘플링 로그
- 모델 버전 태깅

FastAPI 예시:

```python
# gateway.py
import os
import random
from fastapi import FastAPI, Request
from openai import OpenAI

OPENAI_API_KEY = os.environ.get("OPENAI_API_KEY")
OPENAI_FT_MODEL = os.environ.get("OPENAI_FT_MODEL")  # 예: ft:...
VLLM_BASE_URL = os.environ.get("VLLM_BASE_URL", "http://localhost:8000/v1")
VLLM_API_KEY = os.environ.get("VLLM_API_KEY", "local-token")
VLLM_MODEL = os.environ.get("VLLM_MODEL", "./out/qwen3-dolly-qlora/merged")
ROLLOUT = float(os.environ.get("ROLLOUT", "0.2"))  # 20% to vLLM

app = FastAPI()

openai_client = OpenAI(api_key=OPENAI_API_KEY)
local_client = OpenAI(base_url=VLLM_BASE_URL, api_key=VLLM_API_KEY)

@app.post("/chat")
async def chat(req: Request):
    body = await req.json()
    messages = body["messages"]

    use_local = random.random() < ROLLOUT

    if use_local:
        model = VLLM_MODEL
        client = local_client
        upstream = "vllm"
    else:
        model = OPENAI_FT_MODEL
        client = openai_client
        upstream = "openai-ft"

    resp = client.chat.completions.create(
        model=model,
        messages=messages,
        temperature=body.get("temperature", 0.2),
    )

    return {
        "upstream": upstream,
        "model": model,
        "message": resp.choices[0].message,
        "usage": getattr(resp, "usage", None),
    }
```

게이트웨이를 두면 shutdown date가 가까워질 때 전략이 명확해집니다.

- ROLLOUT을 0.2 → 0.5 → 1.0으로 올린다
- 품질/비용/지연이 기준치를 넘으면 롤백한다
- 더 이상 OpenAI ft 모델을 호출하지 않는다

## 평가(governance): grader가 끊기면 평가를 ‘자산’으로 만들어야 한다

OpenAI 문서에는 `/alpha/graders/run`, `/alpha/graders/validate`가 410으로 종료된다고 적혀 있습니다.[^1]

이 변화는 평가 체계 설계에 직접적인 영향을 줍니다.

### 평가 체크리스트

- Golden set을 서비스 단위로 만든다(기능별 200~2,000개 수준)
- Golden set은 “입력만”이 아니라 기대 행동을 rubric으로 명시한다
- 평가 결과(점수)만 저장하지 말고, grader 버전/프롬프트/파라미터를 저장한다
- human label이 들어간 데이터는 감사 로그에 “승인자” 이벤트로 남긴다

OpenAI deprecations 문서에는 eval assertion 안에 model ID를 찾아 교체 모델로 비교하고, grader를 바꿀 경우 인간 라벨과의 일치율을 보라는 식의 현실적인 가이드가 포함돼 있습니다.[^1]

이건 fine-tuning 종료와 별개로, 결국 모든 팀이 겪게 될 “모델 교체” 문제입니다.

## 함정과 트레이드오프: 외부 학습으로 옮기면 편해지는 게 아니라 책임이 이동한다

### 1) 비용 모델이 바뀐다

OpenAI self-serve fine-tuning은 비용/운영 복잡도가 “API 호출”로 숨겨져 있었습니다. 외부 파이프라인은 GPU/스토리지/네트워크/보안 비용이 전면에 드러납니다.

- 작은 모델(0.6B~3B)로도 도메인 성능을 낼 수 있으면 QLoRA가 효율적입니다.[^6]
- 큰 모델이 필요하면, 학습보다 inference 비용이 더 큰 문제로 남습니다.

### 2) 안전과 정책 준수는 자동으로 따라오지 않는다

OpenAI 모델은 정책/안전 필터가 포함된 환경에서 제공됩니다. 자체 모델은 그렇지 않습니다.

- 데이터 정제(PII/저작권/내부 문서 반출) 책임이 팀으로 옵니다.
- 배포 승인 프로세스가 없으면, 내부 감사를 통과하기 어렵습니다.

### 3) 서빙도 “OpenAI compatible”이라는 말만 믿으면 사고 난다

vLLM 문서는 OpenAI-compatible server를 제공한다고 설명하면서도, API key 인증이 보호하지 않는 엔드포인트가 있을 수 있고 reverse proxy 같은 하드닝이 필요하다고 경고합니다.[^8]

OpenAI를 쓰던 팀은 “기본적으로 안전한 managed endpoint”에 익숙합니다. 자체 서빙은 기본이 다릅니다.

## 도입 판단 기준: 무엇을 선택해야 하는가

fine-tuning이 끊긴 뒤 선택지는 보통 4개입니다.

1) Prompting + RAG 강화
2) OpenAI fine-tuned model은 남은 기간 동안만 유지하고, 이후 base model 교체로 흡수
3) 다른 managed fine-tuning(타 벤더)로 이전
4) open-weight 모델 + 자체 학습/서빙

나는 다음 기준으로 나눕니다.

- 품질 기준이 “형식/톤” 중심이면: Prompting/RAG/가드레일로 해결되는 경우가 많습니다.
- 품질 기준이 “도메인 판단”이고 데이터가 내부에만 있으면: 자체 학습이 유리합니다.
- 감사 요구가 강하면: evidence log + model registry가 있는 파이프라인이 먼저입니다.
- shutdown date가 가까우면: 게이트웨이로 병행 운영하면서 위험을 낮춰야 합니다.

결론적으로, 이번 변경은 fine-tuning 기능의 종료가 아니라 **운영 가능한 학습/평가/배포 경로를 내부에서 소유하라는 압력**에 가깝습니다. 그 압력을 감당할 조직적 준비가 되어 있으면 외부 파이프라인은 장기적으로 더 안정적이고, 준비가 없으면 모델 교체 때마다 같은 장애를 반복합니다.

## 참고 자료

- [OpenAI Deprecations](https://developers.openai.com/api/docs/deprecations)
- [OpenAI Deprecations (site_locale=en)](https://developers.openai.com/api/docs/deprecations?site_locale=en)
- [OpenAI API Changelog (Dec 15, 2026: v1/fine_tuning update)](https://developers.openai.com/api/docs/changelog?mw_entry=2026-08-26-4788b40d7e7f18b2)
- [OpenAI API: Supervised fine-tuning 가이드(종료 이후 inference/권한 안내 포함)](https://developers.openai.com/api/docs/guides/supervised-fine-tuning)
- [OpenAI API Reference: Create fine-tuning job(Deprecated, 2026-12-15 shutdown 명시)](https://developers.openai.com/api/reference/resources/fine_tuning/subresources/jobs/methods/create/)
- [vLLM: OpenAI-Compatible Server](https://docs.vllm.ai/en/latest/serving/online_serving/openai_compatible_server/)
- [Hugging Face Transformers: Fine-tune a model(quantization/QLoRA)](https://huggingface.co/docs/transformers/quantization/finetune)
- [Hugging Face PEFT: LoRA reference](https://huggingface.co/docs/peft/package_reference/lora)
- [QLoRA 논문](https://arxiv.org/abs/2305.14314)
- [MLflow Tracking](https://mlflow.org/docs/latest/ml/tracking/)
- [MLflow Model Registry](https://mlflow.org/docs/latest/model-registry/)

[^1]: <https://developers.openai.com/api/docs/deprecations?site_locale=en>
[^2]: <https://developers.openai.com/api/docs/changelog?mw_entry=2026-08-26-4788b40d7e7f18b2>
[^3]: <https://developers.openai.com/api/docs/guides/supervised-fine-tuning>
[^4]: <https://developers.openai.com/api/docs/deprecations>
[^5]: <https://mlflow.org/docs/latest/model-registry/>
[^6]: <https://arxiv.org/abs/2305.14314>
[^7]: <https://mlflow.org/docs/latest/ml/tracking/>
[^8]: <https://docs.vllm.ai/en/latest/serving/online_serving/openai_compatible_server/>
[^9]: <https://huggingface.co/docs/transformers/quantization/finetune>

<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-7990TVG7C7"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'G-7990TVG7C7');
</script>
