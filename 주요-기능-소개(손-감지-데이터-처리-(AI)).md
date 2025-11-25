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
능을 구현한다.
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
<summary>models.py</summary>

```
from django.db import models


class manager(models.Model):
    manager_id = models.AutoField(primary_key=True)
    email = models.EmailField(unique=True)
    name = models.CharField(max_length=50)
    password = models.CharField(max_length=50)
    phone = models.CharField(max_length=50)
    com_name = models.CharField(max_length=50)
    reg_time = models.DateTimeField(auto_now_add=True)
    profile_image = models.ImageField(upload_to='profile_images/', blank=True, null=True)  # 사진 경로

class production(models.Model):
    production_id = models.AutoField(primary_key=True)
    manager_pro_fk = models.ForeignKey('manager', on_delete=models.CASCADE)
    day_production = models.CharField(max_length=50, null=True)
    day_defects = models.CharField(max_length=50, null=True)
    Month_production = models.CharField(max_length=50, null=True)
    date = models.DateTimeField(auto_now_add=True, blank=True)

class sensor(models.Model):
    sensor_id = models.AutoField(primary_key=True)
    temperature = models.DecimalField(max_digits=5, decimal_places=2, null=True)
    humidity = models.DecimalField(max_digits=5, decimal_places=2, null=True)
    pm10 = models.DecimalField(max_digits=5, decimal_places=2, null=True)
    pm25 = models.DecimalField(max_digits=5, decimal_places=2, null=True)
    date = models.DateTimeField(auto_now_add=True, blank=True)


class ovensensor(models.Model):
    oven_id = models.AutoField(primary_key=True)
    temperature = models.DecimalField(max_digits=5, decimal_places=2, null=True)
    humidity = models.DecimalField(max_digits=5, decimal_places=2, null=True)
    date = models.DateTimeField(auto_now_add=True, blank=True)

class post(models.Model):
    post_id = models.AutoField(primary_key=True)
    title = models.CharField(max_length=200)
    text = models.TextField()
    image = models.ImageField(upload_to="%Y/%m/%d")
    #image = models.ImageField(upload_to="image")


class HandDetection(models.Model):
    hand_detected = models.BooleanField(default=False)  # 손 감지 여부 (True: 감지됨, False: 감지되지 않음)
    timestamp = models.DateTimeField(auto_now_add=True)  # 데이터가 생성된 시간

class web(models.Model):
    hand_detected = models.BooleanField(default=False)  # 손 감지 여부 (True: 감지됨, False: 감지되지 않음)
    timestamp = models.DateTimeField(auto_now_add=True)  # 데이터가 생성된 시간


```
</details>

## 🔎 View
<details>
<summary>Image</summary>

<img width="651" height="454" alt="image" src="https://github.com/user-attachments/assets/9c250ea8-4f0b-4a23-be54-aeaab8624610" />


</details>


