# 📌 손 감지 데이터 처리

---


## 📄 개발 과정 내용

하드웨어에서는 그래픽 처리가 빠른 Jetson nano를 사용하여 손을 인식하였을 때 작동을 
중지하는 기능을 구현하고자 한다. 손 인식을 하기위해 카메라를 설치하여 우선적으로 손을 
감지하는 알고리즘을 작성하였다.

<img width="552" height="243" alt="image" src="https://github.com/user-attachments/assets/551ca926-e9ca-4284-88ea-0fa6ef61e750" />


소프트웨어에서는 rovoflow를 사용하여 손 이미지를 라벨링 하여 yolov5를 사용하여 손 이
미지 인식 등의 딥러닝을 진행한다. 그리고 yolov5를 사용하여 해당 데이터로 학습 모델을 
인식한다. 그래서 카메라에 손이 인식 되었을 경우, 해당 손을 인식하여 값을 전달 받는 기
능을 구현한다.<br>

<img width="598" height="274" alt="image" src="https://github.com/user-attachments/assets/d0583593-bfc1-4647-a215-77bf49ba8860" />


#### roboflow를 이용한 손 이미지 라벨링 과정
<img width="639" height="342" alt="image" src="https://github.com/user-attachments/assets/d2919bed-ffd6-4788-89bd-d6afd9c30570" />

#### yolov5를 이용한 손 이미지 딥러닝 학습 결과
<img width="399" height="393" alt="image" src="https://github.com/user-attachments/assets/b9e59feb-fc16-489e-beee-5031850e93fe" />


#### 알고리즘 동작 과정
<img width="595" height="314" alt="image" src="https://github.com/user-attachments/assets/3480c869-cc11-4f72-94ab-038d42d2fcf1" />

---


## ⌨️ code
<details>
<summary>views.py</summary>

```

@api_view(['POST'])
def hand_detection(request):
    """

    하드웨어에서 데이터를 POST 요청으로 보내는 API
    """
    try:
        # 하드웨어에서 보낸 값 (0 또는 1)
        value = request.data.get('status')

        if value is None:
            return Response({'error': 'Status is required'}, status=status.HTTP_400_BAD_REQUEST)

        # 값 저장
        hand_detected = bool(int(value))

        # 최근 값 업데이트
        global last_value
        last_value = int(value)

        return Response({'status': 'success'}, status=status.HTTP_201_CREATED)
    except Exception as e:
        return Response({'error': str(e)}, status=status.HTTP_500_INTERNAL_SERVER_ERROR)

@api_view(['POST'])
def hand_detection2(request):
    """
    하드웨어에서 데이터를 POST 요청으로 보내는 API
    """
    try:
        # 하드웨어에서 보낸 값 (0 또는 1)
        value = request.data.get('status')

        if value is None:
            return Response({'error': 'Status is required'}, status=status.HTTP_400_BAD_REQUEST)

        # 값 저장
        hand_detected = bool(int(value))

        # 최근 값 업데이트
        global last_value
        last_value = int(value)
        # 데이터베이스에 값 저장
        detection = HandDetection(hand_detected=hand_detected)
        detection.save()

        return Response({'status': 'success'}, status=status.HTTP_201_CREATED)
    except Exception as e:
        return Response({'error': str(e)}, status=status.HTTP_500_INTERNAL_SERVER_ERROR)

@api_view(['GET'])
def get_hand_detection(request):
    """
    최근 하드웨어 값을 반환하는 API
    """
    try:
        # 타임스탬프 기준으로 최신 데이터 가져오기
        latest_detection = HandDetection.objects.latest('timestamp')
        hand_detected = 1 if latest_detection.hand_detected else 0  # Boolean 값을 0 또는 1로 변환

        return Response({
            'status': 'success',
            'id': latest_detection.id,
            'value': hand_detected,  # 프론트엔드가 받을 값
            'timestamp': latest_detection.timestamp  # 타임스탬프 추가
        }, status=status.HTTP_200_OK)
    except HandDetection.DoesNotExist:
        # 데이터가 없는 경우 기본값 0 반환
        return Response({
            'status': 'success',
            'id': None,
            'value': 0,  # 기본값
            'timestamp': None  # 기본값
        }, status=status.HTTP_200_OK)
    except Exception as e:
        # 에러 로깅
        print(f"An error occurred: {str(e)}")
        return Response({
            'status': 'error',
            'message': str(e)
        }, status=status.HTTP_500_INTERNAL_SERVER_ERROR)


```
</details>

## 🔎 View
<details>
<summary>Image</summary>

<img width="651" height="454" alt="image" src="https://github.com/user-attachments/assets/9c250ea8-4f0b-4a23-be54-aeaab8624610" />


</details>


