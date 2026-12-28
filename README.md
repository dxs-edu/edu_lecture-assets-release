# edu_lecture-assets-release

DEEPX SDK 교육과정의 실습 파일 배포용 저장소입니다. 파일은 저장소가 아니라 [Releases](https://github.com/dxs-edu/edu_lecture-assets-release/releases)에 있습니다.

## 파일

| Release (tag) | 파일명 | 내용 |
|---|---|---|
| `dx-app-examples_dxs_2.0` | `dx-app-examples_<yyyymmdd>_<commit>.zip` | DX-APP 예제 notebook·모델·실행 script |
| `ultralytics-demo_dxs_2.0` | `ultralytics-demo_<yyyymmdd>_<commit>.zip` | Ultralytics Demo notebook·모델·실행 script·patch |
| `air_opi_scenarios` | `air_opi_scenarios_<yyyymmdd>.zip` | 로봇팔 교육 시나리오 4종(Orange Pi + DX-M1) ROS 2 코드·모델·설치 script |

- 각 Release에는 최신 파일 하나만 있습니다.
- zip은 AES-256으로 암호화되어 있습니다. 비밀번호는 실습 사이트 비밀번호와 같습니다(강의에서 안내).

## 압축 풀기

AES 암호화 zip은 기본 `unzip`이나 Windows 탐색기로 풀리지 않습니다.

```bash
sudo apt install -y p7zip-full     # Ubuntu (Target), 최초 1회
7z x <파일>.zip                    # 예: dx-app-examples_<yyyymmdd>_<commit>.zip
```

Windows에서는 [7-Zip](https://www.7-zip.org/)을 사용합니다.
