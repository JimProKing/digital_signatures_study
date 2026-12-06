# [리얼월드 암호학] 손으로 푸는 디지털 서명

> 해시한 뒤 개인 키로 서명하고 공개 키로 검증한다. 메시지 변조가 걸러지는 것과, 해시 없는 서명이 위조되는 것을 확인한다.

DAY 10에서는 라이브러리의 `sign`과 `verify`를 호출했다. 여기서는 04의 RSA 키(n = 33)와 01의 해시(TH8)로 그 두 함수가 하는 계산을 손으로 한다.

컴퓨터는 쓰지 않는다. 펜과 종이, 그리고 커닝 페이퍼만 있으면 된다. 장난감 크기로 줄였지만 구조는 진짜 알고리즘과 같다. 아래 그림은 실습지를 위에서부터 차례로 자른 것이다. 실습지를 열어 노란 칸을 채우며 따라오면 된다. 정답은 글 맨 아래에 있다.

- **[▶ 브라우저에서 실습지 열기](https://claude.ai/artifact/TLcSTdns1eFgKZkqkVkAVC)** (빈칸에 입력하면 자동 채점)
- **[▶ Colab에서 검산 노트북 실행](https://colab.research.google.com/github/JimProKing/digital_signatures_study/blob/main/practice.ipynb)** (손으로 푼 값을 코드로 확인)
- 깃허브 레포 (인쇄용 `worksheet.html`, 설명서 `guide.md`, 노트북 `practice.ipynb`): https://github.com/JimProKing/digital_signatures_study
- 책: 《리얼월드 암호학》 7.1, 7.3절 서명
- 소요 시간: 약 50분

![디지털 서명 실습지 표제](https://raw.githubusercontent.com/JimProKing/digital_signatures_study/main/img/title.png)

## 커닝 페이퍼

계산하는 내내 펴 두는 표다. 실습지 맨 위에 있다.

![커닝 페이퍼: 표기 규칙과 참고표](https://raw.githubusercontent.com/JimProKing/digital_signatures_study/main/img/cheatsheet.png)

## Part A. 서명하고 검증한다

키는 04의 RSA 그대로다. 공개 키 (n = 33, e = 3), 개인 키 d = 7. 암호화와 반대로 개인 키로 만들고 공개 키로 확인한다.

### 8-1. 메시지를 해시한다 `[직접 조작]`

![공정 8-1: 메시지를 해시한다](https://raw.githubusercontent.com/JimProKing/digital_signatures_study/main/img/step_8-1.png)

> **왜:** 메시지 전체가 아니라 해시에 서명한다. 메시지가 아무리 길어도 서명은 한 번이고, 8-5에서 볼 위조도 막는다.

### 8-2. 개인 키로 서명한다 `[직접 조작]`

![공정 8-2: 개인 키로 서명한다](https://raw.githubusercontent.com/JimProKing/digital_signatures_study/main/img/step_8-2.png)

### 8-3. 공개 키로 검증한다 `[직접 조작]`

![공정 8-3: 공개 키로 검증한다](https://raw.githubusercontent.com/JimProKing/digital_signatures_study/main/img/step_8-3.png)

> **왜:** (h^d)^e = h. 04의 복호화와 같은 수식인데 d와 e를 쓰는 사람이 바뀌었다.

## Part B. 변조와 위조

공격자는 공개 키와 (메시지, 서명) 쌍을 본다. 개인 키는 없다.

### 8-4. 메시지를 바꾸면 검증이 깨지는지 본다 `[공격자 역할]`

![공정 8-4: 메시지를 바꾸면 검증이 깨지는지 본다](https://raw.githubusercontent.com/JimProKing/digital_signatures_study/main/img/step_8-4.png)

### 8-5. 해시 없는 서명을 위조한다 `[공격자 역할]`

![공정 8-5: 해시 없는 서명을 위조한다](https://raw.githubusercontent.com/JimProKing/digital_signatures_study/main/img/step_8-5.png)

> **왜:** 해시를 끼우면 이 공격이 막힌다. s^3이 어떤 메시지의 해시가 되도록 메시지를 찾아야 하는데, 그것은 해시를 거꾸로 푸는 일이다. 실제 RSA 서명은 해시에 패딩까지 더한다(RSA-PSS).

### 8-6. MAC과 서명의 차이를 확인한다 `[확인 문제]`

![공정 8-6: MAC과 서명의 차이를 확인한다](https://raw.githubusercontent.com/JimProKing/digital_signatures_study/main/img/step_8-6.png)

> **왜:** 인증서는 '이 공개 키는 이 이름의 것'이라는 문장에 인증 기관이 서명한 것이다. 04의 중간자 공격을 막는 재료가 이 서명이다.

## 코드로 검산하기 (주피터 노트북)

손으로 푼 값을 Python으로 확인하고, 글자와 키를 바꿔 가며 실험하는 노트북이다. 실습지의 ①~⑥ 단계를 같은 순서로 출력한다. 실행 결과가 저장되어 있어 깃허브에서 그대로 읽을 수도 있다.

- **[▶ Colab에서 바로 실행](https://colab.research.google.com/github/JimProKing/digital_signatures_study/blob/main/practice.ipynb)**
- [깃허브에서 보기](https://github.com/JimProKing/digital_signatures_study/blob/main/practice.ipynb)

노트북 차례:

- 0. 준비
- 1. 서명과 검증 (공정 8-1 ~ 8-4)
- 2. 해시 없는 서명 위조 (공정 8-5)
- 3. 장난감의 한계
- 4. 진짜와 비교: Ed25519
- 5. 직접 해 보기

## 장난감과 진짜의 차이

| | 이 실습 (장난감) | 실제 | 같은 점 |
|---|---|---|---|
| 해시 | TH8 mod 33 | SHA-256 | 메시지가 아니라 해시에 서명한다 |
| 서명 연산 | h^7 mod 33 | RSA-PSS, ECDSA, Ed25519 | 개인 키로 만들고 공개 키로 검증 |
| 패딩 | 없음 | PSS (무작위 패딩) | 해시와 패딩이 위조를 막는다 |
| 쓰임 | 한 쌍 | 인증서, 코드 서명, TLS | 제3자가 검증할 수 있다 |

## 정리

- 서명은 개인 키로, 검증은 공개 키로. 암호화와 방향이 반대다.
- 메시지가 1비트라도 바뀌면 해시가 달라져 검증이 실패한다.
- MAC과 달리 검증자는 서명을 만들 수 없다.

> **함정:** ECDSA에서 서명마다 쓰는 난수가 재사용되거나 치우치면 개인 키가 통째로 복구된다. 다음 모듈에서 직접 해 본다.

---

## 정답

직접 계산한 뒤에 본다. 처음 어긋나는 칸을 찾아 그 칸부터 다시 계산한다.

### 8-1. 메시지를 해시한다

| 블록 | 들어온 h | m | ① h⊕m | ② S-box | ③ 섞기 | ④ S-box | ⑤ 섞기 | ⑥ ⊕h = 새 h |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 1 · `P` | 5A | 50 | **0A** | **CF** | **F3** | **2B** | **B9** | **E3** |
| 2 · `5` | **E3** | 35 | **D6** | **7A** | **AD** | **F7** | **78** | **9B** |
| 3 · 길이 | **9B** | 02 | **99** | **EE** | **E0** | **1C** | **CD** | **56** |

| TH8(P5) | 10진수 | h = mod 33 |
|:-:|:-:|:-:|
| **56** | **86** | **20** |

**보여야 하는 것:** TH8(P5) = `56` = 5 × 16 + 6 = 86, h = `20`

### 8-2. 개인 키로 서명한다

*모두 mod 33*

| h | h^2 | h^4 | h^4 × h^2 | × h = s |
|:-:|:-:|:-:|:-:|:-:|
| 20 | **4** | **16** | **31** | **26** |

**보여야 하는 것:** 서명 s = `26`. 보내는 것은 (`P5`, 26)다.

### 8-3. 공개 키로 검증한다

| s^2 mod 33 | s^3 mod 33 | 메시지에서 구한 h | 같은가? (예/아니오) |
|:-:|:-:|:-:|:-:|
| **16** | **20** | **20** | **예** |

**보여야 하는 것:** s^3 mod 33 = `20` = h. 유효한 서명이다.

### 8-4. 메시지를 바꾸면 검증이 깨지는지 본다

| 블록 | 들어온 h | m | ① h⊕m | ② S-box | ③ 섞기 | ④ S-box | ⑤ 섞기 | ⑥ ⊕h = 새 h |
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| 2 · `9` | **E3** | 39 | **DA** | **7F** | **F8** | **23** | **31** | **D2** |
| 3 · 길이 | **D2** | 02 | **D0** | **7C** | **CB** | **48** | **8C** | **5E** |

| TH8(P9) | 10진수 | mod 33 | s^3 mod 33 | 같은가? (예/아니오) |
|:-:|:-:|:-:|:-:|:-:|
| **5E** | **94** | **28** | 20 | **아니오** |

**보여야 하는 것:** `P9`의 h = `28` ≠ `20`. 검증 실패.

### 8-5. 해시 없는 서명을 위조한다

| 고른 서명 s | s^3 | m = s^3 mod 33 | 그 글자 (A=1 … Z=26) |
|:-:|:-:|:-:|:-:|
| 7 | **343** | **13** | **M** |

**보여야 하는 것:** (m = 13, s = 7)는 검증을 통과한다. 내용을 고를 수는 없지만 유효한 (메시지, 서명) 쌍을 키 없이 만들었다.

### 8-6. MAC과 서명의 차이를 확인한다

|  | 검증자가 위조할 수 있는가? (예/아니오) |
|:-:|:-:|
| MAC | **예** |
| 서명 | **아니오** |

**보여야 하는 것:** MAC은 검증자도 만들 수 있다. 서명은 개인 키 주인만 만들 수 있어서 제3자에게 증거가 된다(부인 방지).

---

- 브라우저 실습지: [실습지 열기](https://claude.ai/artifact/TLcSTdns1eFgKZkqkVkAVC)
- 검산 노트북: [Colab에서 실행](https://colab.research.google.com/github/JimProKing/digital_signatures_study/blob/main/practice.ipynb)
- 실습지, 설명서, 노트북 원본: https://github.com/JimProKing/digital_signatures_study
