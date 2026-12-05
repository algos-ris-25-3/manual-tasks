# Задание №3, вариант 3

$$
A =
\begin{pmatrix}
–8 & –2 & 0 & \cdots & 0 & 0 \\
–8 & –8 & –2 & \cdots & 0 & 0 \\
0 & –8 & –8 & \cdots & 0 & 0 \\
\vdots & \vdots & \vdots & \ddots & \vdots & \vdots \\
0 & 0 & 0 & \cdots & –8 & –2 \\
0 & 0 & 0 & \cdots & –8 & –8
\end{pmatrix}
$$

Порядок матрицы $n = 4$.

### 1. Вывод рекуррентного соотношения
$$\Delta_n=(–8)\cdot M_{11}–(–2)\cdot M_{12}=–8M_{11}+2M_{12}$$

$$M_{11}=\Delta_{n–1}$$
$$
M_{12}=
\begin{vmatrix}
–8 & –2 & 0 & \cdots & 0 \\
0 & –8 & –2 & \cdots & 0 \\
0 & –8 & –8 & \ddots & \vdots \\
\vdots & \vdots & \ddots & \ddots & –2 \\
0 & 0 & \cdots & –8 & –8
\end{vmatrix}
$$

$$M_{12}=–8\Delta_{n–2}$$

$$\Delta_n=–8\Delta_{n–1}+2\cdot (–8\Delta_{n–2})$$
$$\Delta_n=–8\Delta_{n–1}–16\Delta_{n–2}$$

### 2. Составление и решение характеристического уравнения
$$\Delta_n+8\Delta_{n–1}+16\Delta_{n–2}=0$$

$$\lambda^n+8\lambda^{n–1}+16\lambda^{n–2}=0$$

$$\lambda^{2}+8\lambda+16=0$$

$$\lambda_1=\lambda_2=–4$$

### 3. Формула общего решения
$$\Delta_n=(A_1n+A_2)(–4)^n$$

### 4. Расчёт на основе полученной формулы значения определителя матрицы порядка 4 
$$\Delta_1=a\qquad \Delta_1=–8$$

$$\Delta_2=a^2–b\cdot c\qquad\Delta_2=(–8)^2–(–2)\cdot (–8)=48$$

$$\begin{cases}(A_1+A_2)\cdot (–4)=–8\\(2A_1+A_2)\cdot 16=48\end{cases}$$

$$\begin{cases}A_1+A_2=2\\2A_1+A_2=3\end{cases}$$

$$A_1=1\qquad A_2=1$$

$$\Delta_n=(n+1)(–4)^n$$

$$\Delta_4=(4+1)(–4)^4=5\cdot 256=1280$$

### 5. Проверка полученной формулы: вычисление определителя третьего порядка непосредственно и по формуле
$$\Delta_3=(3+1)(–4)^3=4\cdot (–64)=–256$$

$$
\Delta_3=
\begin{vmatrix}
–8 & –2 & 0 \\
–8 & –8 & –2 \\
0 & –8 & –8
\end{vmatrix}
$$

$$
\Delta_3=–8
\begin{vmatrix}
–8 & –2 \\
–8 & –8
\end{vmatrix}
–(–2)
\begin{vmatrix}
–8 & –2 \\
0 & –8
\end{vmatrix}
+0=–8\cdot 48+2\cdot 64=–256
$$