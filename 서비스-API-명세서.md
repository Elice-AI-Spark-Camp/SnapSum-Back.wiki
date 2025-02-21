# 🎯 AI 기반 쇼트폼 영상 제작 서비스 API 명세서

본 문서는 AI 기반 쇼트폼 영상 제작 서비스의 API를 정의합니다. 이 API는 사용자가 입력한 URL을 요약하고, AI를 활용하여 자동으로 이미지를 생성한 후 최종 쇼트폼 영상을 제작하는 데 사용됩니다. 서비스의 흐름은 다음과 같습니다:
1. 사용자가 URL과 플랫폼을 입력하면, 해당 콘텐츠를 요약합니다.
2. 사용자가 원하는 문단을 선택하면, 해당 문단을 기반으로 AI가 이미지를 생성합니다.
3. 사용자가 원하는 음성을 선택하면, TTS를 적용합니다.
4. 생성된 이미지가 제공되며, 원하는 경우 개별 이미지 재생성이 가능합니다.
5. 최종적으로 영상이 생성되며, 사용자는 해당 영상을 조회하고 다운로드할 수 있습니다.

---

## 📌 1. URL 입력 및 플랫폼 선택 (요약 요청)
### **Endpoint:**
**POST** `/summary`

### **Request Body:**
```json
{
  "url": "https://example.com/article",
  "platform": "youtube"
}
```
> `platform` 값: `"youtube"`, `"instagram"`, `"tiktok"`

### **Response:**
```json
{
  "summary_id": 123,
  "summary_text": "첫 번째 문단<br>두 번째 문단<br>세 번째 문단",
  "paragraphs": [
    "첫 번째 문단",
    "두 번째 문단",
    "세 번째 문단"
  ],
  "platform": "youtube"
}
```

---

## 📌 2. 문단 수정
### **Endpoint:**
**PUT** `/summary`

### **Request Body:**
```json
{
  "summary_id": 123,
  "summary_text": "새로운 요약 내용입니다.<br>이 내용은 업데이트되었습니다.<br>문단이 자동으로 나누어집니다."
}
```

### **Response:**
```json
{
  "summary_id": 123,
  "summary_text": "새로운 요약 내용입니다.<br>이 내용은 업데이트되었습니다.<br>문단이 자동으로 나누어집니다.",
  "paragraphs": [
    "새로운 요약 내용입니다.",
    "이 내용은 업데이트되었습니다.",
    "문단이 자동으로 나누어집니다."
  ],
  "platform": "web"
}
```

---

## 📌 3. TTS 음성 선택 저장
### **Endpoint:**
**PATCH** `/summary/{summary_id}/tts`

### **Request Body:**
```json
{
  "voice": "male_1"
}
```

### **Response:**
```json
{
  "message": "음성 선택 완료"
}
```

---

## 📌 4. 모든 문단 AI 이미지 생성
### **Endpoint:**
**POST** `/images/generate-all`

### **Request Body:**
```json
{
  "summary_id": 123,
  "style": "polaroid"
}
```

### **Response:**
```json
{
  "images": [
    { "image_id": "img_001", "image_url": "https://server.com/uploads/img_001.png" },
    { "image_id": "img_002", "image_url": "https://server.com/uploads/img_002.png" }
  ],
  "total_images": 2
}
```
> 모든 선택된 문단에 대해 자동으로 생성된 이미지 개수를 `total_images` 필드에서 확인할 수 있습니다.

---

## 📌 5. AI 이미지 재생성 요청
### **Endpoint:**
**PUT** `/images/{image_id}/regenerate`

> 기존 이미지가 사용자의 기대에 부합하지 않을 경우, 해당 이미지의 문단을 기반으로 새로운 AI 이미지를 생성합니다. 새로운 이미지는 같은 문맥을 유지하면서도 다른 스타일이나 구성을 반영할 수 있습니다.

### **Response:**
```json
{
  "image_id": "img_003",
  "image_url": "https://server.com/uploads/img_003.png"
}
```

---

## 📌 6. 최종 영상 생성 요청
### **Endpoint:**
**POST** `/videos/generate`

### **Request Body:**
```json
{
  "summary_id": 123
}
```

### **Response:**
```json
{
  "video_id": "vid_001",
  "video_url": "https://server.com/videos/vid_001.mp4"
}
```

---

## 📌 7. 생성된 영상 조회
### **Endpoint:**
**GET** `/videos/{video_id}`

### **Response:**
```json
{
  "video_id": "vid_001",
  "video_url": "https://server.com/videos/vid_001.mp4",
  "thumbnail_url": "https://server.com/videos/vid_001_thumbnail.jpg"
}
```
> 응답에 `thumbnail_url`을 포함하여, 프론트엔드에서 영상 미리보기를 손쉽게 표시할 수 있도록 제공합니다.

---

## 📌 8. 향후 확장 가능성
이 API 명세서는 서비스의 기본적인 기능을 설명하며, 향후 확장될 수 있습니다. 예를 들어, 다양한 AI 음성 추가, 더 정교한 영상 편집 기능, 또는 추가적인 플랫폼 지원(예: Facebook Reels, Twitter Videos) 등의 기능이 포함될 수 있습니다. 각 요청과 응답의 형식을 준수하여 원활한 데이터 교환이 가능하도록 합니다.

