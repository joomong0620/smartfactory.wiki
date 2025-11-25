# 📌 불량품 데이터 처리(AI)


<img width="721" height="422" alt="image" src="https://github.com/user-attachments/assets/1dc5623b-eaf8-42e9-9224-51b234e63fa1" />

제품 반죽을 모니터링해서 불량품을 감지하여 품질의 생산성을 높인다


---


## 📄 개발 과정 내용

### 제품 분류 시스템
#### 필요성
- 전체 생산량 중 불량률 감소
  - 작동 중지된 기계의 작동 제어
- 자동 분류를 통해 불량 제품을 조기에 발견하여 전체 생산 과정에서 불량률을 낮춤.
  - 분류 정확성의 증가
  - 정해진 기준에 따라 정확하게 제품을 분류하여 사람이 직접 분리하는 것 보다 정확성이 증가함.

<img width="733" height="201" alt="image" src="https://github.com/user-attachments/assets/18355421-bb69-4659-97ce-e5ff6a8a5ded" />



## YOLOv5를 기반한 인공지능 모델 제작
<img width="1070" height="457" alt="image" src="https://github.com/user-attachments/assets/b4cf7504-06f8-446c-b96e-1df003d42724" />


---


## ⌨️ code
<details>
<summary>views.py</summary>

```
# 클래스 매핑
CLASSES = model.names  # {0: 'bread'}

@csrf_exempt
@api_view(['POST'])
def process_image(request):
    try:
        # 요청 데이터에서 업로드된 파일 가져오기
        uploaded_file = request.FILES.get('image')
        if not uploaded_file:
            return JsonResponse({'error': 'No file uploaded'}, status=400)

        # 업로드된 파일을 저장
        timestamp = datetime.now().strftime('%Y%m%d%H%M%S')
        unique_filename = f"uploaded_{timestamp}.jpg"
        image_path = os.path.join(IMAGE_DIR, unique_filename)

        if not os.path.exists(IMAGE_DIR):
            os.makedirs(IMAGE_DIR)

        with open(image_path, 'wb') as f:
            for chunk in uploaded_file.chunks():
                f.write(chunk)

        # 현재 처리 중인 이미지 출력
        print(f"Processing image: {image_path}")

        # 이미지 로드
        image = cv2.imread(image_path)
        if image is None:
            return JsonResponse({'error': 'Failed to load the image'}, status=400)

        # YOLO 모델로 이미지 감지
        results = model(image, conf=0.9, iou=0.4)  # 신뢰도와 IOU 설정

        # "bread" 클래스만 필터링
        filtered_boxes = [
            box for box in results[0].boxes
            if int(box.cls[0]) == 0 and CLASSES[int(box.cls[0])] == 'bread'
        ]

        # 감지 여부 확인
        bread_detected = len(filtered_boxes) > 0

        if bread_detected:
            # 신뢰도가 가장 높은 "bread" 객체만 선택
            best_box = max(filtered_boxes, key=lambda box: float(box.conf[0]))
            x_min, y_min, x_max, y_max = map(int, best_box.xyxy[0].tolist())
            confidence = float(best_box.conf[0])
            class_name = CLASSES[int(best_box.cls[0])]

            # 바운딩 박스 추가
            image_with_boxes = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)
            cv2.rectangle(image_with_boxes, (x_min, y_min), (x_max, y_max), (0, 255, 0), 2)
            cv2.putText(image_with_boxes, f"{class_name} {confidence:.2f}", (x_min, y_min - 10),
                        cv2.FONT_HERSHEY_SIMPLEX, 0.5, (0, 255, 0), 2)

            # 바운딩 박스 이미지 저장
            output_path = os.path.join(OUTPUT_DIR, f"boxed_{timestamp}.jpg")
            if not os.path.exists(OUTPUT_DIR):
                os.makedirs(OUTPUT_DIR)
            cv2.imwrite(output_path, image_with_boxes)
        else:
            # "bread" 클래스가 감지되지 않으면 바운딩 박스 이미지를 생성하지 않음
            output_path = None

        # 결과 반환
        return JsonResponse({
            'detected_value': 0 if bread_detected else 1,  # 0: bread 감지, 1: 감지 안 됨
            'output_image_path': output_path
        })

    except Exception as e:
        return JsonResponse({'error': str(e)}, status=500)

```
</details>

## 🔎 View
<details>
<summary>Image</summary>

#### 실제 제작물
<img width="357" height="264" alt="image" src="https://github.com/user-attachments/assets/44086bc5-3ca1-4fb0-ba01-e8696c42fe62" />
<img width="309" height="250" alt="image" src="https://github.com/user-attachments/assets/1bf2b897-40ed-4133-bbec-02c684974447" />



</details>


