# 04. 류–타카야나기

> **정보는 물리이고, 어쩌면 물리의 바닥이다.** 그 바닥에서 가장 아름다운 등식: 경계 영역의 *얽힘 엔트로피* 가 벌크 *곡면의 넓이* 와 정확히 같다. 얽힘이 곧 기하다.

## 🎯 핵심 질문

홀로그래피(03)는 "벌크 = 경계"를 선언했다. 하지만 정밀한 사전이 필요하다 — *경계의 어떤 양* 이 *벌크의 어떤 기하* 와 같은가? 류와 타카야나기(2006)는 그 사전의 가장 깊은 항목을 발견했다.

경계 CFT 에서 한 영역 $A$ 를 고른다. $A$ 의 **얽힘 엔트로피** $S_A=-k_B\mathrm{Tr}(\rho_A\ln\rho_A)$ 는, 벌크에서 $A$ 의 경계 $\partial A$ 에 *고정된 채 벌크로 늘어진 최소 곡면* $\gamma_A$ 의 넓이로 주어진다:

$$\boxed{\,S_A = \frac{\mathrm{Area}(\gamma_A)}{4 G\hbar}\,}$$

베켄슈타인–호킹 공식 $S_{\rm BH}=A/4G\hbar$ 와 *같은 형태* 다. 차이는 $\gamma_A$ 가 지평선이 아니라 *임의 영역의 얽힘을 재는 최소 곡면* 이라는 것. 핵심 질문: **양자 얽힘이 어떻게 기하학적 넓이로 측정되는가?** 이 등식이 "얽힘 = 기하", 곧 시공간이 얽힘으로 짜인다는 가장 직접적 증거다. (→ L5 holographic-principle, → L3 quantum-information)

## 🌍 어디서 나타나나

- **L3 (얽힘 엔트로피):** 좌변은 순수한 L3 양자정보량 — von Neumann 엔트로피. RT 는 이 추상적 양에 *기하학적 살* 을 입힌다.
- **L4 (블랙홀 엔트로피):** 우변의 $1/4G\hbar$ 은 베켄슈타인–호킹(02)과 같은 계수. 블랙홀 엔트로피는 지평선이 $\gamma_A$ 가 되는 RT 의 특수례.
- **L5 (창발 기하):** $S_A$ 를 바꾸면 $\gamma_A$ 가 바뀌고, 곧 *벌크 기하가 얽힘에 반응* 한다. 얽힘 패턴이 시공간을 결정한다(05 ER=EPR).
- **L1·L2 (CFT 와 보편 계수):** 2차원 CFT 의 $S=(c/3)\ln(\ell/\epsilon)$ 는 *중심전하 $c$* 만으로 정해지는 보편 결과 — RT 가 이를 기하로 재현한다.

## 🔍 직관의 함정

**함정 1 — "$\gamma_A$ 는 $A$ 와 같은 차원의 면."** $\gamma_A$ 는 벌크로 *늘어진* 곡면이다. 경계 $\partial A$ 를 테두리로 삼아 한 차원 높은 벌크 속으로 *최소 넓이* 가 되도록 매달린다.

**함정 2 — "얽힘 엔트로피는 발산하니 무의미."** 연속장에서 $S_A$ 는 자외선 발산한다 — 그것이 바로 $(c/3)\ln(\ell/\epsilon)$ 의 $\ln\epsilon$ 항이다. 격자 절단 $\epsilon$ 으로 규제하면 *보편적 계수* $c/3$ 가 추출된다. 발산은 버그가 아니라 *영역 법칙의 신호*.

**함정 3 — "RT 는 정적인 사진."** 동적·시간 의존 상황에선 HRT(Hubeny–Rangamani–Takayanagi)로 일반화 — *극값* 곡면을 쓴다. 양자보정은 양자 극단 곡면(QES). RT 는 그 정적 극한.

**함정 4 — "최소 곡면은 그냥 측지선."** 2D 에선 측지선이지만 일반 차원에선 *최소 넓이 초곡면*. 그리고 그것이 *경계 영역의 얽힘* 을 잰다는 게 핵심 — 단순 기하 문제가 아니다. (→ emergent-spacetime)

## ⚙️ 제1원리 유도

**2차원 CFT 의 얽힘 엔트로피를 유도하고, RT 가 그것을 기하로 재현함을 보인다.**

**1단계 — CFT 쪽: 복제 트릭(replica trick).** 1+1 차원 CFT 에서 길이 $\ell$ 인 구간 $A$ 의 얽힘 엔트로피를 $S_A=-\partial_n \mathrm{Tr}\rho_A^n\big|_{n=1}$ 로 계산한다. $\mathrm{Tr}\rho_A^n$ 은 $n$-겹 가지친 리만면 위의 분배함수와 같고, 구간의 두 끝점에 *비틀림 연산자*(twist operator, 등각차원 $\Delta_n=\frac{c}{12}(n-\frac1n)$)가 놓인다. 두 끝점 사이 두점 함수는

$$\mathrm{Tr}\rho_A^n = \left(\frac{\ell}{\epsilon}\right)^{-2\Delta_n} = \left(\frac{\ell}{\epsilon}\right)^{-\frac{c}{6}(n-1/n)}$$

($\epsilon$ 은 자외선 절단). 따라서

$$S_A = -\partial_n \mathrm{Tr}\rho_A^n\Big|_{n=1} = -\partial_n\exp\!\left[-\tfrac{c}{6}\big(n-\tfrac1n\big)\ln\tfrac{\ell}{\epsilon}\right]\Big|_{n=1}.$$

지수 안 미분 $\partial_n[n-1/n]|_{n=1}=1+1=2$ 이고 $n=1$ 에서 지수는 0(즉 값 1)이므로

$$S_A = \frac{c}{6}\cdot 2\cdot\ln\frac{\ell}{\epsilon} = \frac{c}{3}\ln\frac{\ell}{\epsilon}. \qquad \square$$

이것이 2D CFT 얽힘 엔트로피의 *보편* 결과 — 중심전하 $c$ 와 구간 길이 $\ell$ 의 로그.

**2단계 — RT 쪽: 측지선 길이로 재현.** $\mathrm{AdS}_3$ 의 푸앵카레 계량 $ds^2=L_{\rm AdS}^2(dz^2+dx^2)/z^2$ 에서, 경계 구간 끝점 $x=0,\ell$ ($z=\epsilon$)을 잇는 *측지선*(최소 길이 곡선) $\gamma_A$ 의 길이는 잘 알려진 적분으로

$$\mathrm{Length}(\gamma_A) = 2 L_{\rm AdS}\,\ln\frac{\ell}{\epsilon}.$$

RT 공식 $S_A=\mathrm{Length}(\gamma_A)/4G\hbar$ 에 대입:

$$S_A = \frac{2L_{\rm AdS}}{4G\hbar}\ln\frac{\ell}{\epsilon} = \frac{L_{\rm AdS}}{2G\hbar}\ln\frac{\ell}{\epsilon}.$$

브라운–헨노 중심전하 공식 $c=\dfrac{3L_{\rm AdS}}{2G\hbar}$ 를 쓰면 $\dfrac{L_{\rm AdS}}{2G\hbar}=\dfrac{c}{3}$, 즉

$$S_A = \frac{c}{3}\ln\frac{\ell}{\epsilon}. \qquad \square$$

**CFT 의 복제 트릭과 벌크의 측지선이 정확히 같은 $\dfrac{c}{3}\ln\dfrac{\ell}{\epsilon}$ 를 준다.** 좌변(얽힘)과 우변(기하)이 *유도로* 일치 — RT 공식이 2D 에서 *검증* 된다. 얽힘 엔트로피가 곧 곡면 넓이다.

### 실험 1 — RT 로그 법칙 피팅

2D CFT 얽힘 엔트로피가 $\dfrac{c}{3}\ln(\ell/\epsilon)$ 의 로그 의존성을 따르는지, 자유 페르미온 사슬(중심전하 $c=1$)에서 수치로 확인하고 $c$ 를 복원한다.

```python
import numpy as np

def free_fermion_EE(L, ell):
    """길이 L 의 1D 자유 페르미온(half-filling) 사슬에서
       길이 ell 구간의 얽힘 엔트로피 (Peschel 의 상관행렬 방법, nat)."""
    # 바닥상태 상관행렬 C_ij = sin(pi (i-j)/2)/(pi (i-j)) (i≠j), 1/2 (i=j)
    idx = np.arange(ell)
    d = idx[:, None] - idx[None, :]
    with np.errstate(divide='ignore', invalid='ignore'):
        C = np.sin(np.pi * d / 2) / (np.pi * d)
    C[np.eye(ell, dtype=bool)] = 0.5
    nu = np.linalg.eigvalsh(C)
    nu = np.clip(nu, 1e-12, 1 - 1e-12)
    # S = -sum [nu ln nu + (1-nu) ln(1-nu)]
    return -np.sum(nu * np.log(nu) + (1 - nu) * np.log(1 - nu))

ells = np.array([8, 16, 24, 32, 48, 64])
S = np.array([free_fermion_EE(400, ell) for ell in ells])

for ell, s in zip(ells, S):
    print(f"ell = {ell:3d}   S = {s:.4f} nat")

# S = (c/3) ln(ell) + const  로 피팅 → 기울기에서 c 복원
slope, intercept = np.polyfit(np.log(ells), S, 1)
c_fit = 3 * slope
print(f"\n로그 기울기 = {slope:.4f}  →  c = 3*기울기 = {c_fit:.3f}")
print("자유 페르미온의 중심전하 c=1 에 가까움 → S=(c/3)ln(ell/eps) 확인.")
```

기울기 $\times 3$ 이 $c\approx1$ 로 복원된다 — 얽힘 엔트로피가 $(c/3)\ln\ell$ 의 로그 법칙을 따르고, RT 공식이 예측한 보편 계수가 *실재* 함을 보인다.

## 🧪 실험·관측 증거

- **CFT 와 벌크의 일치:** 위 유도처럼 다수의 경우(구간·여러 구간·유한 온도)에서 CFT 얽힘 엔트로피와 RT 곡면 넓이가 *정확히* 일치한다 — 강력한 이론적 증거.
- **수치 검증(실험 1):** 격자 모형의 얽힘 엔트로피가 $(c/3)\ln\ell$ 로그 법칙을 따름이 실험실 수치로 재현된다.
- **양자 시뮬레이터:** 냉각원자·이온덫에서 작은 계의 얽힘 엔트로피(2차 Rényi)가 직접 측정됐다(Islam 외 2015 등) — 얽힘 엔트로피가 *측정 가능량* 임을 확립.
- **강결합 정합성:** RT 로 계산한 열적 얽힘 엔트로피가 CFT 의 열역학과 부합.

> 정직한 표시: RT 의 *기하학적 해석* 은 AdS/CFT 안에서 성립한다 — 현실 우주에서 "얽힘이 시공간을 짠다"는 외삽은 매혹적이나 미검증. 얽힘 엔트로피 *자체* 는 실재·측정 가능하지만, 그것이 *우리 시공간의 기하* 라는 주장은 가설이다.

## 🔬 경계

- **AdS 한정:** RT 의 기하적 의미는 AdS/CFT 안에서 엄밀. de Sitter·평탄 우주로의 확장은 미완.
- **양자 보정:** RT 는 고전 중력 극한. 양자 보정은 $S_A=\mathrm{Area}/4G+S_{\rm bulk}$(FLM)와 양자 극단 곡면(QES)으로 정밀화되며 이는 정보 역설(01)의 섬 공식과 직결.
- **다중 영역의 얽힘 구조:** 셋 이상의 영역 얽힘(다자 얽힘)을 RT 가 *완전히* 포착하는지는 미해결.
- **증명의 위상:** RT 는 Lewkowycz–Maldacena(2013)가 복제 트릭으로 *유도* 했으나, 그 전제(AdS/CFT)가 추측임은 변함없다. (→ L5 holographic-principle)

## 🧬 횡단 원리

이 문서의 심장. **얽힘 = 기하** — 좌변의 양자정보가 우변의 시공간 넓이와 같다 — 는 정보가 시공간의 *재료* 임을 가장 직접적으로 말하는 등식이다.

- **L3 (von Neumann 엔트로피의 기하화):** L3 에서 벨 상태의 얽힘 엔트로피가 $\ln2$ 임을 밀도행렬로 끌어냈다. RT 는 *바로 그 양* — $S_A=-\mathrm{Tr}(\rho_A\ln\rho_A)$ — 에 *넓이* 라는 몸을 준다. 추상적 얽힘 비트가 *기하학적 면적* 으로 환산된다. 같은 von Neumann 엔트로피가 L3 에선 자원의 회계, L5 에선 시공간의 직물이다 — *하나의 양, 두 얼굴*. (→ L3 quantum-information)
- **L2·L4 (베켄슈타인의 일반화):** 02 의 $S_{\rm BH}=A/4G\hbar$ 는 *지평선* 의 면적 엔트로피였다. RT 는 이를 *임의 영역의 얽힘* 으로 일반화한다 — $\gamma_A$ 가 지평선이 되는 특수례가 블랙홀이다. 베켄슈타인의 면적 법칙이 "얽힘 엔트로피의 기하 처방"임이 드러난다. 정보=면적(02)의 *왜* 가 여기서 답해진다: 면적은 *얽힘* 을 세고 있었다. (→ L4 black-holes)
- **L5 (창발 시공간):** $S_A$ 를 조절하면 $\gamma_A$ 가 움직이고, 곧 *벌크 기하가 얽힘에 반응* 한다. 두 영역의 얽힘을 끊으면 그 사이 벌크가 *늘어나 끊긴다*(Van Raamsdonk 2010). 시공간의 연결성이 얽힘에서 온다 — ER=EPR(05) 의 직전 단계.

하나의 원리: **얽힘 엔트로피는 시공간이 정보로 짜인 직물의 바늘땀이다.** 란다우어의 비트, 벨 상태의 $\ln2$, 블랙홀의 면적, RT 의 곡면은 모두 *같은 얽힘의 회계* 가 레이어마다 다른 옷을 입은 것이다.

## 🪜 창발

- **RT → ER=EPR:** "얽힘을 끊으면 시공간이 찢긴다"는 RT 의 함의가, "얽힌 쌍 = 웜홀"이라는 ER=EPR(05)로 자란다.
- **RT → 텐서 네트워크:** 이산화된 RT 는 *텐서 네트워크*(MERA)로 구현되어, 벌크 기하가 경계 얽힘의 그래프로 *창발* 한다(Ch6-02, → emergent-spacetime).
- **RT → 섬 공식:** 양자 극단 곡면으로의 일반화가 Page 곡선(01)을 재현 — 정보 역설 해소의 핵심 도구.

## 📐 예측·반증

- **로그 법칙:** 2D CFT 얽힘 엔트로피는 $\dfrac{c}{3}\ln(\ell/\epsilon)$ 를 *반드시* 따른다 — 실험 1 이 $c\approx1$ 로 확인. 다른 보편 계수가 나오면 반증.
- **강한 부분가법성(SSA):** RT 곡면은 양자정보의 부등식(강한 부분가법성)을 자동으로 만족해야 한다 — 최소 곡면 기하가 이를 보장(검증됨).
- **CFT–벌크 일치:** 임의 영역 배치에서 CFT 얽힘 엔트로피 = RT 넓이. 한 건의 불일치가 반증.
- **반증선:** 얽힘 엔트로피가 최소 곡면 넓이와 어긋나는 정밀 계산이 AdS/CFT 안에서 나오면 RT 가 무너진다. 현재까지 일치.

## 🤔 다음 질문

RT 는 "얽힘을 끊으면 벌크가 찢어진다"고 말한다. 그렇다면 *얽힘 그 자체* 가 시공간의 연결을 *만드는* 것 아닌가? 두 멀리 떨어진 입자가 얽혀 있으면, 그 사이에 *시공간의 다리* — 웜홀 — 가 있다는 뜻인가? 이것이 ER=EPR(05. ER=EPR)의 급진적 가설이다. 얽힘이 곧 시공간의 바느질이다.

---

🧩 **Principle** — 경계 영역의 얽힘 엔트로피 = 벌크 최소 곡면 넓이, $S_A=\mathrm{Area}(\gamma_A)/4G\hbar$. 2D 에선 복제 트릭과 측지선이 함께 $\dfrac{c}{3}\ln\dfrac{\ell}{\epsilon}$ 를 준다.
🔬 **Boundary** — 기하적 해석은 AdS/CFT 안에서만 엄밀. 양자 보정·다자 얽힘·de Sitter 확장은 열려 있고, 전제(AdS/CFT)는 추측이다.
🪜 **Emergence** — 얽힘=기하는 ER=EPR(얽힘=웜홀)·텐서 네트워크·섬 공식으로 자란다.

## 📝 연습문제

<details>
<summary><b>🟢 기초 — 로그 법칙에서 중심전하 읽기</b></summary>

<br/>

어떤 2D CFT 에서 구간 길이 $\ell=10\epsilon$ 일 때 얽힘 엔트로피가 $S=0.768$ nat, $\ell=100\epsilon$ 일 때 $S=1.535$ nat 로 측정됐다. $S=(c/3)\ln(\ell/\epsilon)$ 를 써서 중심전하 $c$ 를 구하라.

<br/>

**풀이.** 두 식의 차를 취하면 절단 $\epsilon$ 의존성이 상쇄된다: $S_2-S_1=\frac{c}{3}\ln(\ell_2/\ell_1)=\frac{c}{3}\ln(100\epsilon/10\epsilon)=\frac{c}{3}\ln10$. 수치: $1.535-0.768=0.767=\frac{c}{3}(2.3026)$. 따라서 $c=3\times0.767/2.3026=2.301/2.3026\approx1.0$. 중심전하 $c=1$ — 자유 보존(혹은 디랙 페르미온) CFT. 핵심은 *차분* 으로 비물리적 절단을 없애고 *보편 계수* 만 추출한 것. $\square$

</details>

<details>
<summary><b>🟡 심화 — AdS₃ 측지선이 로그를 주는 이유</b></summary>

<br/>

$\mathrm{AdS}_3$ 푸앵카레 계량 $ds^2=L_{\rm AdS}^2(dz^2+dx^2)/z^2$ 에서 경계의 두 점 $x=0,\ \ell$($z=\epsilon$)을 잇는 측지선 길이가 $2L_{\rm AdS}\ln(\ell/\epsilon)$ 임을, 측지선이 반원 $x^2+z^2=(\ell/2)^2$ 중심을 $x=\ell/2$ 로 한 형태임을 이용해 개략 유도하라.

<br/>

**풀이.** 정적 측지선은 $z$–$x$ 평면의 반원 $z=\sqrt{(\ell/2)^2-(x-\ell/2)^2}$. 호 길이 $\mathcal{L}=\int \frac{L_{\rm AdS}}{z}\sqrt{1+(dz/dx)^2}\,dx$. 반원 매개변수 $x-\ell/2=(\ell/2)\cos\theta,\ z=(\ell/2)\sin\theta$ 로 두면 $\sqrt{dz^2+dx^2}=(\ell/2)d\theta$, $z=(\ell/2)\sin\theta$, 따라서 적분은 $\int L_{\rm AdS}\frac{(\ell/2)d\theta}{(\ell/2)\sin\theta}=L_{\rm AdS}\int\frac{d\theta}{\sin\theta}$. 적분 구간은 절단 $z=\epsilon$ 에서 끝나므로 $\theta_{\min}\approx 2\epsilon/\ell$ 부터 $\pi-\theta_{\min}$ 까지. $\int d\theta/\sin\theta=\ln|\tan(\theta/2)|$ 이고 양끝 대칭이므로 $\mathcal{L}=2L_{\rm AdS}\ln(\cot(\theta_{\min}/2))\approx2L_{\rm AdS}\ln(\ell/\epsilon)$. RT: $S=\mathcal{L}/4G\hbar=\frac{L_{\rm AdS}}{2G\hbar}\ln(\ell/\epsilon)=\frac{c}{3}\ln(\ell/\epsilon)$. *기하학(측지선)이 정보(얽힘)를 재현* 한다. $\square$

</details>

<details>
<summary><b>🔴 논문 비평 — "얽힘이 시공간을 짠다"는 어디까지 도출인가</b></summary>

<br/>

Van Raamsdonk (2010)는 RT 로부터 "경계 얽힘을 줄이면 벌크가 둘로 찢어진다"고 논했고, 이는 "시공간이 얽힘에서 창발한다"는 표어로 이어졌다. (a) RT 가 *논리적으로* 함의하는 것과 (b) 이 표어의 정직한 경계를 평가하라.

<br/>

**비평 요지.** (a) RT 의 직접 함의: 경계 두 영역 사이 상호정보(얽힘)를 0 으로 보내면, 둘을 잇는 RT 곡면 넓이가 발산/분리되어 벌크 측지 연결이 끊긴다 — *AdS/CFT 안에서* 얽힘과 벌크 연결성이 정량적으로 묶임을 보인다. 이는 강력한 결과다. (b) 경계: (i) 도출은 *AdS/CFT 를 전제* 하므로, 그 전제(추측)를 넘어선 "우리 우주의 시공간이 얽힘에서 창발"은 외삽이다. (ii) "창발"의 *방향성*(얽힘이 먼저, 기하가 나중)은 쌍대성 자체엔 없다 — 쌍대성은 대칭적이고, 방향은 *선택된 해석*. (iii) 고전 기하 수준의 결과이며 완전 양자중력에서의 지위는 미완. (iv) 다자 얽힘·시간 의존 상황의 일반화는 진행 중. 정직한 진술: "RT 는 *AdS 안에서* 얽힘과 벌크 연결성의 정량적 등식을 확립했고, 이는 '얽힘=기하'를 강하게 지지한다. 그러나 '우리 시공간이 얽힘에서 창발한다'는 매혹적 *해석*이지 모형 독립적 *정리*가 아니다." 가장 시적인 표어일수록 도출과 외삽의 선을 분명히 그어야 한다. $\square$

</details>

---

<div align="center">

[◀ 이전: 03. 홀로그래피](./03-holography.md) · [📚 README](../README.md) · [다음: 05. ER=EPR ▶](./05-er-epr.md)

</div>
