# MVSplat의 비Lambertian 실패 분석과 반사 층 adapter

이 저장소는 두 장의 입력 영상에서 3차원 장면을 복원하는 MVSplat이 반사와 광택이 있는 표면(비Lambertian 표면)에서 실패하는 원인을 분석하고, 고정한 MVSplat 위에 작은 모듈을 더해 그 실패를 줄일 수 있는지 시험한 코드와 보고서를 담고 있습니다. 주제가 sparse view 3D reconstruction인 수업 팀 프로젝트의 작업물입니다.

- **들어 있는 것.** 분석과 실험 스크립트(`analysis/`), 환경 설치 스크립트(`scripts/`), 환경별 package 목록(`envs/`), 보고서(`notes/`), 최신 실험의 요약 수치(`outputs/nl_methods/*/summary.txt`)입니다.
- **들어 있지 않은 것.** 자료(약 90 GB), checkpoint, 실행 출력(약 6 GB), 실행 기록입니다. 받는 방법은 아래 "자료와 checkpoint"에 있습니다.
- **MVSplat 원본.** `MVSplat/`은 [donydchen/mvsplat](https://github.com/donydchen/mvsplat)의 commit `01f9a28`을 수정 없이 가리키는 submodule입니다. 이 저장소의 코드는 MVSplat을 바깥에서 불러 쓰고(import, forward hook), 원본 파일을 고치지 않습니다.

## 현재까지의 결론

자세한 근거는 `notes/`의 보고서에 있습니다. 아래 수치의 조건(장면 집합, 구간)은 각 보고서를 따릅니다.

1. **재현.** 공개 checkpoint로 RealEstate10K(RE10K) test의 Peak Signal to Noise Ratio(PSNR) / Structural Similarity(SSIM) / Learned Perceptual Image Patch Similarity(LPIPS)가 26.387 / 0.8690 / 0.1284로 나왔습니다. 논문 값은 26.39 / 0.869 / 0.128입니다.
2. **실패의 위치.** 반사 검출기가 가리킨 영역은 texture와 밝기를 맞춘 비교에서도 오차가 더 큽니다. 이 차이를 "초과 오차"라고 부르고, 방법의 평가 기준으로 씁니다.
3. **학습 없는 규칙.** target 시점에 가까운 입력 view에 더 큰 가중치를 주는 규칙(Unstructured Lumigraph Rendering 방식)은 PSNR을 0.35 dB 올리고 초과 오차를 8.5% 줄입니다.
4. **반사 층.** 표면 Gaussian과 별도로, 더 먼 깊이에 반사 Gaussian을 두는 구조입니다. 층의 내용을 사전학습 분해 모델(Marigold)에서 가져오고 view 두 장을 더 써서 장면별로 맞추면 초과 오차가 28% 줄어듭니다. 그러나 두 장의 입력만으로 층을 켤 위치를 정하는 adapter는 아직 이득을 내지 못했습니다(−0.02 dB).

## 저장소 구조

```
.
├── MVSplat/     submodule: MVSplat 원본 (수정 없음)
├── analysis/    분석과 실험 스크립트 63개 (아래 "스크립트 색인")
├── scripts/     환경 설치, 자료 내려받기
├── envs/        conda 환경 6개의 pip freeze 목록
├── notes/       보고서와 실험 계획, 그림
└── outputs/     실행 출력. 저장소에는 nl_methods/*/summary*.txt만 포함
```

`datasets/`, `checkpoints/`, `downloads/`, `logs/`는 각자의 장비에만 두며 `.gitignore`가 제외합니다.

## 받기

```bash
git clone --recurse-submodules <이 저장소의 주소>
cd <저장소 폴더>

# MVSplat의 설정은 자신의 폴더 아래에서 자료와 checkpoint를 찾으므로 link를 만듭니다.
mkdir -p datasets checkpoints outputs
ln -s ../datasets MVSplat/datasets
ln -s ../checkpoints MVSplat/checkpoints
ln -s ../outputs MVSplat/outputs
```

## 환경

대부분의 스크립트는 `mvsplat` 환경에서 실행합니다. 검출기와 matching 모델은 서로 요구하는 PyTorch 판이 달라서 각각 별도의 환경을 씁니다.

| 환경 | Python | 핵심 package | 이 환경에서 실행하는 스크립트 |
|---|---|---|---|
| `mvsplat` | 3.10 | torch 2.1.2 (CUDA 11.8), diff-gaussian-rasterization-modified | 아래에 따로 적지 않은 모든 스크립트 |
| `roma` | 3.12 | romatch 0.1.2, torch 2.14.1 | `roma_checks.py`, `roma_inspect.py`, `roma_pred.py`, `stage3_lighting_detector.py`, `stage4_roma_displacement.py`, `stage5_light_shape.py` |
| `marigold` | 3.11 | diffusers 0.39.0, transformers 4.57.6, torch 2.5.1 (CUDA 12.4) | `specular_detectors_run_round2.py`, `nl_export_monodepth.py`, `nl_loop13_marigold_train.py maps` |
| `intrinsic` | 3.11 | compphoto/Intrinsic, torch 2.14.1 | `specular_detectors_run_intrinsic.py`, `nl_export_intrinsic.py` |
| `sam3` | 3.12 | transformers 5.22.2, torch 2.10.0 (CUDA 12.8) | `specular_detectors_run_sam3.py` |
| `ura` | 3.11 | unreflectanything 1.1.1, torch 2.9.1 | `specular_detectors_run_ura.py` |

- **`mvsplat` 환경.** `scripts/setup_env.sh`가 만듭니다. MVSplat의 README대로만 설치하면 rasterizer의 build가 실패하므로, 이 스크립트는 환경 안에 CUDA 11.8 compiler를 설치하고 setuptools를 69.5.1로, numpy를 1.26.4로 고정합니다. RTX 4060(8 GB)에서 확인했습니다.
- **나머지 환경.** 설치 스크립트는 없습니다. `envs/<환경 이름>.txt`가 실제로 쓴 환경의 `pip freeze` 결과이므로, 같은 Python 판으로 환경을 만든 뒤 `pip install -r envs/<환경 이름>.txt`로 맞출 수 있습니다. 이름에 `+cu`가 붙은 PyTorch는 PyTorch의 wheel 저장소(`--index-url https://download.pytorch.org/whl/<cu 판>`)를 지정해야 받아집니다.
- **모델 가중치.** Marigold, Depth Anything V2, SAM 3는 처음 실행할 때 Hugging Face에서 내려받습니다. 받기 전에 Hugging Face에서 사용 승인을 요구하는 모델이 있으면 계정으로 로그인해야 합니다.

## 자료와 checkpoint

스크립트는 아래 위치를 가정합니다.

```
datasets/re10k/test/           RE10K test, pixelSplat 형식 (.torch chunk와 index.json). 평가 장면 6,474개
datasets/re10k_subset/train/   RE10K 학습 chunk 3개 (장면 39개). adapter 학습에 사용
datasets/acid/test/            Aerial Coastline Imagery Dataset(ACID) test
datasets/dtu/test/             DTU. MVSplat의 src/scripts/convert_dtu.py로 변환
checkpoints/re10k.ckpt         MVSplat 공개 checkpoint
checkpoints/acid.ckpt
```

- **받는 곳.** 자료와 checkpoint의 주소는 `MVSplat/README.md`의 "Acquiring Datasets"와 "Running the Code"에 있습니다. RE10K와 ACID는 pixelSplat이 배포하는 chunk 형식을 그대로 씁니다.
- **내려받기 도구.** `scripts/fetch_stream_zip.sh URL DEST_DIR LOG_FILE`은 zip을 받으면서 바로 풉니다. pixelSplat의 자료 서버가 이어받기를 지원하지 않아서, 전송이 끊기면 처음부터 다시 받습니다.

## 실행 방법

`mvsplat` 환경의 스크립트는 `MVSplat/`을 작업 위치로 두고, `analysis/`를 Python 경로에 더해 실행합니다. 스크립트마다 맨 위 docstring에 목적, 입력, 출력, 사용법이 있습니다.

```bash
conda activate mvsplat
cd MVSplat
PYTHONPATH=../analysis python ../analysis/nl_loop10_layer_fit.py ../outputs/nl_methods/loop13_xlay_fit_marigold --kinds xlay --content marigold_res
```

이 명령은 명시적 반사 층을 장면별로 맞추고, 결과 표를 출력 폴더의 `summary.txt`에 씁니다.

실험은 앞 단계의 출력을 읽으므로 아래 순서를 따릅니다.

1. `stage1_per_target.py`가 test target 19,422개의 지표와 진단값을 계산합니다.
2. `select_outliers.py`가 특이한 target을 고르고, `stage2_*.py`가 그 target의 픽셀 지도와 viewer를 만듭니다.
3. `stage3_internals.py`가 분석 장면 483개의 MVSplat 내부 값(깊이 분포의 통계, matching 증거, target 렌더링)을 `outputs/stage3_lighting/internals/`에 저장합니다. 이후의 모든 실험이 이 파일을 읽습니다.
4. `specular_detectors_run_*.py`가 같은 장면의 검출기 지도를 `outputs/specular_detectors/`에 저장합니다.
5. `nl_*.py`가 3과 4의 출력을 읽어 방법을 시험합니다. 실험별 명령과 출력 위치는 `notes/2026-11-28_nonlambertian_methods/report.md`의 "부록: 재현 경로"에 표로 있습니다.

GPU 메모리가 8 GB인 장비에서는 작업을 동시에 두 개까지만 실행하십시오. 다섯 개를 함께 실행했을 때 각 작업이 약 6배 느려졌습니다.

## 보고서

| 파일 | 내용 |
|---|---|
| `notes/2026-10-05_mvsplat_progress.md` | 재현, 평가 설정의 결함, 실패 유형 |
| `notes/2026-10-07_lighting_report/report.md` | 시점에 따른 조명 차이가 실패의 원인인지 검증 |
| `notes/2026-10-14_next_experiment_specular_detectors.md` | 반사 검출기 실험의 계획 (실행 전에 고정) |
| `notes/2026-11-07_detector_sweep_round2.md` | 검출기 문헌 조사와 2차 실행의 계획 |
| `notes/2026-11-28_nonlambertian_methods/report.md` | 방법 탐색: 문헌 조사, 방법 유도, Loop 1부터 13까지의 실험과 해석 |

## 스크립트 색인

이름의 앞부분이 연구 단위를 나타냅니다. 표의 순서는 실행 순서와 같습니다.

### 재현, 평가 기준, 특이 장면 (2026-10-05)

| 스크립트 | 역할 |
|---|---|
| `metric_variants.py` | 구현 선택(평균 방식, LPIPS backbone 등)이 PSNR, SSIM, LPIPS를 얼마나 바꾸는지 측정 |
| `calib_pairs.py` | 입력 frame 간격이 물리적으로 무엇을 뜻하는지 보정 (모델 없이) |
| `calib_model_pass.py` | 기준 보정을 위한 target별 진단값과 alpha 통계 |
| `calib_figures.py` | 실패 기준 논의용 그림 |
| `stage1_per_target.py` | Stage 1: 공식 RE10K test index의 모든 target에 대한 지표와 진단값 |
| `select_outliers.py` | Stage 1 표에서 묶음별로 특이한 target 선정 |
| `stage2_maps.py` | Stage 2: 선정한 target의 픽셀 지도 (오차, SSIM, LPIPS, 깊이, alpha) |
| `stage2_panels.py` | Stage 2 지도를 target별 panel과 묶음별 개요로 정리 |
| `stage2_viewer.py` | 실패 유형을 표시하고 내보내는 HTML viewer 생성 |
| `roma_checks.py` | RoMa(Robust Dense Feature Matching)로 입력 사이의 overlap, target 포함 범위, 정답 pose 점검 |
| `roma_inspect.py` | RoMa 결과에 대한 후속 점검 두 가지 |
| `roma_pred.py` | MVSplat의 예측 영상에 RoMa 적용 |
| `roma_summary.py` | RoMa 점검 요약: overlap 척도에 대한 검토와 정답 pose 감사 |
| `costvolume_export.py` | viewer 장면의 cost volume 내보내기 |
| `costvolume_viewer.py` | cost volume을 탐색하는 HTML 생성 |
| `find_paper_scenes.py` | 논문 그림에 나온 RE10K test 장면을 영상 matching으로 찾기 |

### 조명 연구 (2026-10-07)

| 스크립트 | 역할 |
|---|---|
| `stage3_internals.py` | Stage 3, 1부: 분석 장면의 MVSplat 내부 값과 target 렌더링 저장 (이후 실험의 공통 입력) |
| `stage3_lighting_detector.py` | Stage 3, 2부: 두 입력 사이에서 시점에 따라 변하는 highlight 검출 |
| `stage3_region_tests.py` | Stage 3, 3부: 팀이 표시한 영역에서 조명 가설 검정 |
| `stage4_teacher.py` | Stage 4, 1부: 시간축 정보로 만든 기준 지도 (사람의 표시 없이) |
| `stage4_internals.py` | Stage 4, 2부: 픽셀별 cost volume 통계와 feature |
| `stage4_analysis.py` | Stage 4, 3부: 사람의 표시 없이 조명 가설 검정 |
| `stage4_roma_displacement.py` | Stage 4, 4부: 조명 영역 주변의 기하 왜곡을 MVSplat의 깊이 없이 측정 |
| `stage5_light_shape.py` | Stage 5, 1부: 밝은 조명 영역과 두 입력 사이의 모양 변화 |
| `stage5_analysis.py` | Stage 5, 2부: 모양이 변하는 조명 영역이 렌더링을 깨뜨리는지 검정 |

### 제안서 단계의 보조 분석 (2026-10-14, 2026-10-15)

| 스크립트 | 역할 |
|---|---|
| `oracle_pairs.py` | 같은 target을 여러 입력 쌍으로 렌더링 (쌍 선택의 상한 측정, 1부) |
| `oracle_analysis.py` | 쌍 선택의 여유와 그 가운데 기하로 설명되는 몫 (2부) |
| `depth_pdf_patterns.py` | MVSplat의 깊이 분포에 조명 모양의 무늬가 나타나는지 탐색 |
| `ring_contrast_check.py` | 가장자리 대비와 밝기를 맞춘 뒤에도 조명 주변의 오차가 큰지 확인 |
| `proposal_figures.py`, `proposal_figures_v2.py` | 제안 발표용 그림 |

### 반사 검출기 실험 (2026-10-15, 2026-11-07)

| 스크립트 | 역할 |
|---|---|
| `specular_detectors_run_ura.py` | 1차: UnReflectAnything의 highlight 지도 |
| `specular_detectors_run_intrinsic.py` | 1차: Careaga와 Aksoy의 분해에서 얻은 양의 잔차 지도 |
| `specular_detectors_analysis.py` | 1차 분석: 기준 장면에서의 검출 범위와 대규모 오차 검정 |
| `specular_detectors_robustness.py` | 1차 결과의 사후 강건성 확인 |
| `specular_detectors_run_round2.py` | 2차: Marigold, DMS46, 두 view 불일치 지도 |
| `specular_detectors_run_sam3.py` | 2차: SAM 3의 text prompt mask |
| `specular_detectors_round2_stage1.py` | 2차, 1단계: 기준 장면과 검출 범위 장면 40개 |
| `specular_detectors_round2_full.py` | 2차, 전체: 조건을 맞춘 초과 오차와 검출기 진단 |

### 방법 탐색 (2026-11-28, 2026-11-29)

| 스크립트 | 역할 |
|---|---|
| `nl_common.py` | 공용 코드: 모델과 장면 적재, 기여 buffer, 영역 정의, 기록 |
| `nl_summarize.py` | 실험 요약: 지표와 영역별 오차의 paired 차이, bootstrap 구간 |
| `nl_loop1_view_blend.py` | Loop 1: target 렌더링에서 두 입력 view를 섞는 방식 |
| `nl_loop1b_what_ulr_fixes.py` | Loop 1b: target 시점 기반 가중치가 무엇을 고치는지, 규칙의 변형 |
| `nl_loop2_geometry.py` | Loop 2: 고정한 모델의 기하에 대한 개입 (학습 없음) |
| `nl_diag_virtual_depth.py` | 진단: 비확산 잔차가 표면의 무늬처럼 움직이는지, 가상 깊이의 층처럼 움직이는지 |
| `nl_loop3_blend_head.py` | Loop 3: 시점에 따라 view를 섞는 작은 학습 head |
| `nl_loop4_final_eval.py` | Loop 4: 학습 없는 규칙을 분석 장면 483개에서 평가 |
| `nl_loop5_failure_cue.py` | Loop 5: 두 입력의 불일치가 target의 실패 위치를 예측하는지 |
| `nl_loop6_split_blend.py` | Loop 6: 확산과 비확산 성분으로 나눈 view 가중치 |
| `nl_loop7_excess_anatomy.py` | Loop 7: 비Lambertian 영역의 초과 오차 분해 |
| `nl_loop8_reliability.py` | Loop 8: 두 입력만으로 각 Gaussian을 교차 검증 |
| `nl_loop8b_cue_screen.py` | Loop 8b: 입력만으로 계산한 양이 어느 view가 정답에 가까운지 알려 주는지 |
| `nl_full_test.py` | 전체 test(RE10K 6,474개 장면, 또는 ACID)에서 view 가중치 변형 평가 |
| `nl_panels.py` | 규칙의 정성 비교 그림 |
| `nl_export_intrinsic.py` | 입력 view의 확산 영상 내보내기 (`intrinsic` 환경) |
| `nl_export_monodepth.py` | 입력 view의 단안 깊이 내보내기 (`marigold` 환경) |
| `nl_adapter.py` | Loop 9: 반사 구조를 담은 adapter의 정의, 학습(`train`), 평가(`eval`). Loop 13의 명시적 층과 주파수 curriculum 포함 |
| `nl_loop10_layer_fit.py` | Loop 10: 반사 구조의 parameter를 장면별로 맞춰 구조의 상한 측정. Loop 13의 명시적 층 적합 포함 |
| `nl_loop11_tto.py` | Loop 11: 두 입력만으로 반사 층을 맞추는 test time 적합 |
| `nl_loop12_distill.py` | Loop 12: 장면별 적합을 교사로 삼는 증류 (`labels`, `train`) |
| `nl_loop13_teacher_bands.py` | Loop 13: 교사의 이득이 색, 깊이, 주파수 대역 가운데 어디에서 오는지 분해 |
| `nl_loop13_marigold_train.py` | Loop 13: 학습 frame의 Marigold 지도 계산 (`frames`, `maps`) |
| `nl_loop13_panels.py` | Loop 13: 명시적 층의 그림 |

## 출처

- MVSplat: Chen 외, "MVSplat: Efficient 3D Gaussian Splatting from Sparse Multi-View Images" (ECCV 2024). 코드는 MIT License입니다.
- 자료 형식과 평가 index: pixelSplat (Charatan 외, CVPR 2024).
- 사용한 사전학습 모델의 출처와 설정은 각 스크립트의 docstring과 `notes/2026-11-07_detector_sweep_round2.md`에 있습니다.
