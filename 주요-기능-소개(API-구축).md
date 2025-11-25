# 📌 API 구축
---


## 📄 API 전체 구조
- 로그인 API<br>
- 이메일 중복 확인 API<br>
- 사용자 프로필 업데이트 API<br>
- 하드웨어 데이터 POST 요청 API<br>
- 이미지 업로드 게시물 처리 API<br>
- 손 하드웨어 값 반환 API<br>
- 빵 모델  모델 감지 값 반환 API<br>
- 온습도 API<br>
- 관리자 API<br>
- 생산 데이터 API <br>
- 센서 데이터 관리 API <br>
- 오븐 센서 데이터 관리 API <br>


---


## ⌨️ code
<details>
<summary>views.py</summary>

```
@api_view(['GET', 'PATCH'])
def update_profile(request):
    """
    사용자 프로필 업데이트 API
    """
    if request.method == "GET":
        try:
            # JSON 데이터 파싱
            data = json.loads(request.body)
            email = data.get("email")
            name = data.get("name")
            phone = data.get("phone")
            company_name = data.get("com_name")
            profile_image = request.FILES.get("profile_image")

            # 사용자 확인
            user_manager = manager.objects.filter(email=email).first()
            if not user_manager:
                return JsonResponse({"error": "해당 사용자가 존재하지 않습니다."}, status=404)

            # 이메일 중복 체크
            new_email = data.get("new_email")
            if new_email and new_email != user_manager.email:
                # 중복 이메일 확인
                if manager.objects.filter(email=new_email).exists():
                    return JsonResponse({"error": "중복된 이메일이 존재합니다."}, status=400)
                else:
                    user_manager.email = new_email

            # 사용자 정보 업데이트
            user_manager.name = name if name else user_manager.name
            user_manager.phone = phone if phone else user_manager.phone
            user_manager.com_name = company_name if company_name else user_manager.com_name

            # 프로필 이미지 업데이트
            if profile_image:
                user_manager.profile_image.save(profile_image.name, profile_image)

            # 변경 사항 저장
            user_manager.save()

            return JsonResponse(
                {"message": "프로필이 성공적으로 업데이트되었습니다."},
                status=200,
                json_dumps_params={'ensure_ascii': False}
            )

        except json.JSONDecodeError:
            return JsonResponse({"error": "잘못된 JSON 데이터입니다."}, status=400)
        except Exception as e:
            return JsonResponse({"error": str(e)}, status=500)

    return JsonResponse({"error": "허용되지 않은 메서드입니다."}, status=405)


```
</details>

## 🔎 View
<details>
<summary>Image</summary>

<img width="1858" height="270" alt="image" src="https://github.com/user-attachments/assets/91b2da12-425c-40ea-b0ff-0c33001fc19e" />


</details>


