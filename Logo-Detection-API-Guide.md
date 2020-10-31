## 로고 인식 및 이미지 처리 API

### 로고 인식
이미지에서 브랜드 로고에 해당하는 부분을 인식합니다.

**[Request]**
```
POST /predict
```
FormData로 image를 전송합니다. png, jpg, jpeg 형식을 지원합니다.

**[Response]**
* 인식된 각각의 로고를 둘러싼 bounding box의 좌표들을 리턴합니다.
```
HTTP 200
{
    "boxes": [[203.2543100629534,280.38138457707,291.056124823434,307.2524530547006],[448.17743028913225,277.0742453847613,521.2885529654367,307.9938622883388],[359.41433225359236,182.85775065422058,432.0913778032575,309.1329656328474]]
}
```
n개의 bounding box가 있을 때, i번째 bounding box에 대하여(i = 0, 1, 2, ...) "boxes"의 값은 아래와 같은 순서로 구성됩니다.
```
[
    [xmin_1, ymin_1, xmax_1, ymax_1],
    [xmin_2, ymin_2, xmax_2, ymax_2],
    ...
    [xmin_n, ymin_n, xmax_n, ymax_n]
]
```

### 로고 인식 결과 시각화
bonunding box 또는 로고 모자이크 결과를 시각화한 이미지를 리턴합니다.
> 서비스 로직과는 무관하나, 인식 모델 테스트 및 디버깅 용으로 사용되는 API입니다.<br>
> [시각화 API 테스트 예제 클라이언트](https://github.com/osamhack2020/Cloud_BlurPencil_GonNyong4/blob/master/logo_detection/test_clients/test_all.html)

**[Request]**
* bounding box 시각화
```
POST /predict?visualize=bbox
```
* 로고 모자이크 시각화
```
POST /predict?visualize=blur
```
* 기본값(시각화 없음)
```
POST /predict?visualize=none
```
> 이 경우, visualize 파라미터를 명시하지 않은 경우와 동일하게 boxes만 리턴합니다.

FormData로 image를 전송합니다. png, jpg, jpeg 형식을 지원합니다.

**[Response]**
Request에서 전송한 이미지에 bounding box / 모자이크 결과가 표현된 이미지가 리턴됩니다.

### Threshold Parameters
```
POST /predict?visualize=none&score_threshold=0.2&nms_iou_threshold=0.5
```
* score_threshold (default = 0.5)
인식 결과를 필터링하기 위한 최소한의 confidence score 값입니다.
즉, confidence score가 score_threshold 값 이상인 인식 결과만 리턴됩니다.

* nms_iou_threshold (default = 0.2)
NMS(Non-Maximum Suppresiion)에 사용되는 IoU threshold 값입니다.

### 이미지 모자이크 처리
이미지에서, 지정된 bounding box 좌표 내부를 모자이크(box blur) 처리합니다.\

**[Request]**
> [Blur API 테스트 예제 클라이언트](https://github.com/osamhack2020/Cloud_BlurPencil_GonNyong4/blob/master/logo_detection/test_clients/test_blur.html)
```
POST /blur
```
FormData에
* JSON Array 형식의 bounding box 좌표 (mimetype: text)
* 모자이크 할 이미지 (mimetype: image/*)
를 넣어 전송합니다.

**[Response]**
* blob으로 모자이크 처리 된 이미지를 리턴합니다.