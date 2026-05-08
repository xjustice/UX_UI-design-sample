# 🎨 TIGER_QSS 스타일 정의 완전 가이드

네, 맞습니다! **`TIGER_QSS`는 프로그램의 디자인을 정의하는 코드**입니다.

---

## 🖼️ 비유: CSS (웹 디자인)과 같음

```
웹사이트:           PyQt6 프로그램:
HTML (구조)    ←→   PyQt6 코드 (구조)
CSS (디자인)   ←→   QSS (디자인)
```

**QSS = Qt Style Sheet** (PyQt6 전용 스타일 언어)

---

## 📝 TIGER_QSS 코드 분석

```python
TIGER_QSS = """
    QMainWindow { background-color: #A5A5A5; }
    QPushButton { ... }
    QTableWidget { ... }
"""
```

### **1️⃣ 가장 상단: 메인 창**

```python
QMainWindow { background-color: #A5A5A5; }
```

| 요소 | 의미 |
|------|------|
| `QMainWindow` | 프로그램의 **전체 창** |
| `background-color` | **배경색** |
| `#A5A5A5` | **회색** (RGB 16진법) |

**시각화**:
```
┌──────────────────────────┐
│  [전체 배경: 밝은 회색]   │  ← background-color: #A5A5A5
│                          │
│  (여기가 QMainWindow)    │
└──────────────────────────┘
```

---

### **2️⃣ 텍스트 입력 창**

```python
QLineEdit { 
    border: 2px solid #888;           /* 테두리 */
    border-radius: 12px;              /* 모서리 둥글기 */
    padding: 4px 12px;                /* 안쪽 여백 */
    background: white;                /* 배경색 */
    selection-background-color: #3875D7;  /* 선택 시 파란색 */
}
```

**시각화**:
```
Before (스타일 없음):        After (TIGER_QSS 적용):
┌─────────────────┐         ┌─────────────────┐
│ 검색어 입력     │         │ 검색어 입력     │
└─────────────────┘         └─────────────────┘
 (각지고 밋밋함)            (둥글고 세련됨)
```

| 속성 | 값 | 의미 |
|------|-----|------|
| `border` | `2px solid #888` | 2픽셀 회색 테두리 |
| `border-radius` | `12px` | 모서리를 12픽셀 둥글게 |
| `padding` | `4px 12px` | 위아래 4px, 좌우 12px 여백 |
| `background` | `white` | 배경은 흰색 |
| `selection-background-color` | `#3875D7` | 드래그할 때 파란색 |

---

### **3️⃣ 버튼**

```python
QPushButton {
    background: qlineargradient(x1:0, y1:0, x2:0, y2:1, 
                                stop:0 #FFF, 
                                stop:0.5 #D1D1D1, 
                                stop:1 #B1B1B1);
    border: 1px solid #555;
    border-radius: 6px;
    padding: 6px 15px;
    font-weight: bold;
    color: #333;
}
```

**이 코드가 하는 일**:

| 속성 | 의미 |
|------|------|
| `qlineargradient(...)` | **그래디언트** (색이 변하는 효과) |
| `stop:0 #FFF` | 위쪽은 흰색(#FFF) |
| `stop:0.5 #D1D1D1` | 중간은 밝은 회색 |
| `stop:1 #B1B1D1` | 아래쪽은 어두운 회색 |
| `border` | 테두리 |
| `border-radius` | 둥근 모서리 |
| `font-weight: bold` | **굵은 글씨** |
| `color: #333` | 글씨색 어두운 회색 |

**시각화**:
```
버튼의 그래디언트 효과:

#FFF (흰색)  ┌─────────┐
             │ 버튼    │
#D1D1D1 (회색)  │         │
             │         │
#B1B1B1 (어두움) └─────────┘

(위에서 아래로 색이 변함 → 입체감 표현)
```

**마우스 상태별 버튼**:
```python
QPushButton:hover { 
    background: qlineargradient(...);  /* 마우스 올려놓으면 색 변함 */
}
QPushButton:pressed { 
    background: #3875D7;  /* 클릭하면 파란색 */
    color: white;         /* 글씨는 흰색 */
}
```

---

### **4️⃣ 테이블 (표)**

```python
QTableWidget { 
    gridline-color: #D1D1D1;              /* 칸 구분선 색 */
    background-color: white;              /* 배경 흰색 */
    alternate-background-color: #F0F5FF;  /* 줄마다 색 번갈아가기 */
    selection-background-color: #3875D7;  /* 선택 시 파란색 */
}
```

**시각화**:
```
┌──────────┬──────────┬──────────┐
│ Subject  │ From     │ Date     │  ← 헤더 (파란색)
├──────────┼──────────┼──────────┤
│ 회의     │ 김철수   │ 2024-1-1 │  ← 흰색 줄
├──────────┼──────────┼──────────┤
│ 보고서   │ 이영희   │ 2024-1-2 │  ← 옅은 파란색 줄 (alternate)
├──────────┼──────────┼──────────┤
│ 공지     │ 박영준   │ 2024-1-3 │  ← 흰색 줄
└──────────┴──────────┴──────────┘
  (선택하면 → 파란색 배경)
```

**테이블 헤더 (맨 위 행)**:
```python
QHeaderView::section {
    background: qlineargradient(x1:0, y1:0, x2:0, y2:1, 
                                stop:0 #6094E3, stop:1 #2960B5);
    color: white;           /* 글씨 흰색 */
    font-weight: bold;      /* 굵은 글씨 */
    padding: 5px;           /* 안쪽 여백 */
    border: 0.5px solid #1A4280;  /* 테두리 */
}
```

**헤더의 그래디언트**:
```
밝은 파란색 #6094E3  ┌──────────────┐
                    │ Subject│From  │
어두운 파란색 #2960B5 └──────────────┘
```

---

### **5️⃣ 프리뷰 영역**

```python
#PreviewContainer { 
    background-color: #C6C6C6;  /* 회색 배경 */
    border-left: 2px solid #999;  /* 왼쪽 테두리 */
}

#PreviewTitle { 
    font-weight: bold;     /* 굵은 글씨 */
    color: #333;           /* 어두운 글씨색 */
    padding: 5px;          /* 여백 */
    background: #D1D1D1;   /* 약간 더 밝은 회색 */
    border-bottom: 1px solid #999;  /* 아래 테두리 */
}

QTextEdit#EmailPreview { 
    background: white;     /* 흰색 배경 */
    border: none;          /* 테두리 없음 */
    font-family: sans-serif;
    font-size: 10pt;       /* 글자 크기 10포인트 */
    line-height: 1.5;      /* 줄 높이 */
}
```

**시각화**:
```
┌─────────────────────────────┐
│ Main  (PreviewTitle)        │  ← 어두운 회색 배경
├─────────────────────────────┤
│                             │
│  이메일 전체 내용           │  ← 흰색 배경
│  (EmailPreview)             │     줄간격 1.5배
│                             │
└─────────────────────────────┘
```

---

### **6️⃣ 분할선 (Splitter)**

```python
QSplitter::handle { 
    background-color: #999;     /* 회색 */
    width: 4px;                 /* 너비 4픽셀 */
}

QSplitter::handle:hover { 
    background-color: #3875D7;  /* 마우스 올리면 파란색 */
}
```

**시각화**:
```
테이블      분할선    프리뷰
┌────────┐║║┌──────────┐
│        │║║│          │
│        │║║│  (이부분 │
│        │║║│   드래그 │
│        │║║│   하면   │
│        │║║│   크기   │
│        │║║│   조절)  │
└────────┘║║└──────────┘
    ↑    너비 4px, 마우스 올리면 파란색
```

---

## 🎨 색상 코드 설명

```python
#A5A5A5  ← RGB 16진법
 ││││││
 ││├─ 녹색 (A5)
 │└─ 파란색 (A5)
 └─ 빨간색 (A5)
```

**자주 쓰이는 색상**:

| 코드 | 색상 | 용도 |
|------|------|------|
| `#FFF` 또는 `#FFFFFF` | 흰색 | 배경, 텍스트 입력창 |
| `#000` 또는 `#000000` | 검은색 | 글씨색 |
| `#A5A5A5` | 밝은 회색 | 메인 배경 |
| `#D1D1D1` | 중간 회색 | 헤더, 라벨 |
| `#999` | 어두운 회색 | 테두리 |
| `#3875D7` | 파란색 | 선택, 강조 |
| `#F0F5FF` | 옅은 파란색 | 표의 번갈아 줄 |

---

## ✏️ 스타일 바꾸는 예시

### **예시 1: 전체 배경색 변경**

```python
# 원본
QMainWindow { background-color: #A5A5A5; }  # 회색

# 수정
QMainWindow { background-color: #E8E8E8; }  # 더 밝은 회색
```

### **예시 2: 버튼 색 변경 (클릭 시)**

```python
# 원본
QPushButton:pressed { 
    background: #3875D7;  # 파란색
    color: white; 
}

# 수정
QPushButton:pressed { 
    background: #FF6B6B;  # 빨간색으로 변경
    color: white; 
}
```

### **예시 3: 테이블 헤더 색 변경**

```python
# 원본
QHeaderView::section {
    background: qlineargradient(..., stop:0 #6094E3, stop:1 #2960B5);
}

# 수정 (초록색으로)
QHeaderView::section {
    background: qlineargradient(x1:0, y1:0, x2:0, y2:1, 
                                stop:0 #90EE90, 
                                stop:1 #228B22);
}
```

---

## 🎯 요약

| 부분 | 역할 | 예시 |
|------|------|------|
| **QMainWindow** | 전체 창 배경 | 회색(#A5A5A5) |
| **QLineEdit** | 입력창 | 흰색, 둥근 모서리 |
| **QPushButton** | 버튼 | 그래디언트, 마우스 상태별 색 |
| **QTableWidget** | 표 | 번갈아 줄, 파란 선택 |
| **QTextEdit** | 텍스트 표시 | 흰색 배경 |
| **QSplitter** | 분할선 | 회색, 드래그 가능 |

---

## 💡 쉽게 기억하기

```
TIGER_QSS는 마치 '페인트칠'과 같습니다.

구조 (PyQt6 코드)
    ↓ [TIGER_QSS로 페인트칠]
디자인 (색상, 모양, 효과)
```

**"왜 QSS가 필요한가?"**
- 없으면: 모든 버튼이 회색, 밋밋한 기본 디자인
- 있으면: 색상 조화, 그래디언트, 둥근 모서리 → 세련된 느낌 ✨

질문이 있으면 언제든지 물어보세요! 😊

---------------------------------------


예시
# --- UI 스타일 (Tiger Aqua Style) ---
TIGER_QSS = """
    QMainWindow { background-color: #A5A5A5; }
    QWidget#Central { background-color: #C6C6C6; border-top: 1px solid #707070; }
    
    QLineEdit { 
        border: 2px solid #888; border-radius: 12px; padding: 4px 12px; 
        background: white; selection-background-color: #3875D7;
    }
    
    QPushButton {
        background: qlineargradient(x1:0, y1:0, x2:0, y2:1, stop:0 #FFF, stop:0.5 #D1D1D1, stop:1 #B1B1B1);
        border: 1px solid #555; border-radius: 6px; padding: 6px 15px;
        font-weight: bold; color: #333;
    }
    QPushButton:hover { background: qlineargradient(x1:0, y1:0, x2:0, y2:1, stop:0 #FFF, stop:1 #D1D1D1); }
    QPushButton:pressed { background: #3875D7; color: white; }

    QTableWidget { 
        gridline-color: #D1D1D1; background-color: white;
        alternate-background-color: #F0F5FF; selection-background-color: #3875D7;
    }
    QHeaderView::section {
        background: qlineargradient(x1:0, y1:0, x2:0, y2:1, stop:0 #6094E3, stop:1 #2960B5);
        color: white; font-weight: bold; padding: 5px; border: 0.5px solid #1A4280;
    }
    
    #PreviewContainer { background-color: #C6C6C6; border-left: 2px solid #999; }
    #PreviewTitle { font-weight: bold; color: #333; padding: 5px; background: #D1D1D1; border-bottom: 1px solid #999; }
    QTextEdit#EmailPreview { background: white; border: none; font-family: sans-serif; font-size: 10pt; line-height: 1.5; }

    QSplitter::handle { background-color: #999; width: 4px; }
    QSplitter::handle:hover { background-color: #3875D7; }


"""
