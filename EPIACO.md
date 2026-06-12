# Rangkuman Cara Kerja EPIACO Berdasarkan Rumus

## 1. Gambaran Umum EPIACO

EPIACO (*Emergency Path-planning Improved Ant Colony Optimization*) merupakan pengembangan dari algoritma Ant Colony Optimization (ACO) untuk perencanaan jalur evakuasi pada lingkungan kompleks dan dinamis. Algoritma ini dirancang untuk:

* mempercepat konvergensi,
* mengurangi local optimum,
* menghasilkan jalur lebih pendek,
* mengurangi turning angle,
* meningkatkan kualitas evakuasi.

EPIACO memperbaiki ACO tradisional melalui:

1. Adaptive initial pheromone setting
2. Improved heuristic function
3. Adaptive pheromone volatility factor
4. Adaptive pheromone update rule
5. Improved state transition probability
6. Adaptive pseudorandom transfer strategy
7. Path smoothing

---

# 2. Adaptive Initial Pheromone Setting

ACO tradisional menggunakan pheromone awal yang sama pada seluruh node sehingga pencarian awal bersifat acak dan lambat. EPIACO memperbaiki distribusi pheromone awal dengan mempertimbangkan hubungan posisi antara start, current node, next node, dan goal.

[
\tau_{ij}(0)=
\begin{cases}
a_0 \times e^{\frac{d_{SE}}{d_{Si}+d_{ij}+d_{jE}}},
&
j\in C
\
0,
&
otherwise
\end{cases}
]

Semakin kecil total jarak:

[
d_{Si}+d_{ij}+d_{jE}
]

maka pheromone awal semakin besar sehingga node yang lebih dekat menuju goal lebih diprioritaskan.

---

# 3. Improved Heuristic Function

ACO tradisional hanya mempertimbangkan jarak antar node sehingga sering mengalami blind search dan local optimum. EPIACO memperbaiki heuristic dengan memasukkan:

* jarak menuju goal,
* arah target,
* adaptive damping coefficient.

[
\eta_{ij}(t)=
\frac{\lambda}
{\varepsilon_1 d_{ij}+\varepsilon_2 d_{jE}}
\times e^{\cos\phi}
]

Adaptive damping coefficient:

[
\lambda=
\begin{cases}
\dfrac{N_{cmax}-N_c}{N_{cmax}},
&
N_c\neq N_{cmax}
\
\dfrac{1}{N_{cmax}},
&
N_c=N_{cmax}
\end{cases}
]

Target direction angle:

[
\phi=
\arccos
\left(
\frac{
d_{iE}^2+d_{ij}^2-d_{jE}^2
}{
2d_{iE}d_{ij}
}
\right)
]

Heuristic ini membuat semut lebih terarah menuju goal dan mempercepat konvergensi.

---

# 4. Adaptive Pheromone Volatility Factor

Untuk menjaga keseimbangan eksplorasi dan eksploitasi, EPIACO menggunakan volatilitas pheromone adaptif.

[
\rho(t+1)=
\begin{cases}
\dfrac{N_{cmax}}{N_{cmax}+N_c}\times \rho(t),
&
\rho(t)\ge\rho_{min}
\
\rho_{min},
&
otherwise
\end{cases}
]

Pada iterasi awal evaporasi pheromone lebih besar untuk meningkatkan eksplorasi, sedangkan pada iterasi akhir evaporasi mengecil agar pencarian fokus pada solusi optimal.

---

# 5. Adaptive Pheromone Update Rule

Pheromone diperbarui dengan mempertimbangkan kualitas jalur masing-masing semut.

[
\tau_{ij}(t+1)
==============

(1-\rho)\times\tau_{ij}(t)
+
\sum_{k=1}^{K}\Delta^{*}\tau_{ij}^{k}(t)
]

Modified pheromone increment:

[
\Delta^{*}\tau_{ij}^{k}(t)=
\begin{cases}
\dfrac{\mu Q}{L_k},
&
\text{if ant }k\text{ travels on point }i\text{ to point }j
\
0,
&
otherwise
\end{cases}
]

Normalization factor:

[
\mu=
\frac{
L_{worst}-L_k
}{
L_{worst}-L_{best}
}
]

Jalur terbaik memperoleh pheromone lebih besar sehingga mempercepat konvergensi global.

---

# 6. MAX-MIN Ant System

Untuk mencegah stagnasi pheromone, EPIACO membatasi rentang pheromone menggunakan MAX-MIN Ant System.

[
\tau_{ij}(t)=
\begin{cases}
\tau_{max},
&
\tau_{ij}(t)\ge\tau_{max}
\
\tau_{ij}(t),
&
\tau_{max}>\tau_{ij}(t)>\tau_{min}
\
\tau_{min},
&
\tau_{ij}(t)\le\tau_{min}
\end{cases}
]

Batas pheromone:

[
\tau_{max}=
\frac{2}{1-\rho}
\times
\frac{1}{L_{best}}
+
\frac{1}{L_{best}}
]

[
\tau_{min}=
\frac{\tau_{max}}{N_c}
]

Tujuannya untuk menghindari pheromone terlalu besar maupun terlalu kecil agar pencarian tetap stabil.

---

# 7. Improved State Transition Probability

EPIACO menambahkan obstacle avoidance factor untuk mengurangi deadlock dan meningkatkan keamanan jalur.

Obstacle avoidance factor:

[
avoid_j=
\frac{N_j}{A_j}
]

Probabilitas perpindahan:

[
P_{ij}^{k}(t)=
\begin{cases}
\dfrac{
[\tau_{ij}(t)]^\alpha
[\eta_{ij}(t)]^\beta
[avoid_j]^\gamma
}{
\sum_{j\in allowed_k}
[\tau_{ij}(t)]^\alpha
[\eta_{ij}(t)]^\beta
[avoid_j]^\gamma
},
&
j\in allowed_k
\
0,
&
otherwise
\end{cases}
]

Probabilitas dipengaruhi oleh:

* pheromone,
* heuristic,
* obstacle avoidance.

Node yang dekat obstacle akan memiliki probabilitas lebih kecil untuk dipilih.

---

# 8. Adaptive Pseudorandom Transfer Strategy

Strategi ini digunakan untuk menjaga keseimbangan antara:

* eksplorasi global,
* eksploitasi solusi terbaik.

Pemilihan node berikut dilakukan menggunakan:

[
j=
\begin{cases}
argmax
{
[\tau_{ij}]^\alpha
[\eta_{ij}]^\beta
[avoid_j]^\gamma
},
&
q\le q_0
\
P_{ij}^{k}(t),
&
otherwise
\end{cases}
]

Keterangan:

* jika (q \le q_0), semut memilih node terbaik secara deterministik menggunakan nilai maksimum,
* jika (q > q_0), semut memilih node berdasarkan probabilitas transisi.

Adaptive threshold dihitung menggunakan:

[
q_0=
\delta_0
\times
\exp
\left(
-\frac12
\left(
\frac{N_c}{N_{cmax}}
\right)^2
\right)
]

Pada iterasi awal:

* nilai (q_0) besar,
* algoritma lebih fokus pada eksploitasi jalur terbaik.

Pada iterasi akhir:

* nilai (q_0) mengecil,
* eksplorasi global meningkat untuk menghindari local optimum.

---

# 9. Path Smoothing

Path smoothing digunakan untuk:

* menghilangkan titik redundan,
* mengurangi belokan tajam,
* memperhalus jalur.

Jika dua titik dapat dihubungkan langsung tanpa memotong obstacle, maka titik di antaranya dihapus sehingga jalur menjadi lebih pendek dan realistis untuk evakuasi.

Contoh:

Sebelum smoothing:

```text id="aw7yxo"
(S, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, E)
```

Sesudah smoothing:

```text id="r20v5d"
(S, 6, 9, 10, 14, E)
```

---

# 10. Evaluation Function

Kinerja EPIACO dievaluasi menggunakan fungsi performa komprehensif:

[
F=
0.5PL
+
0.3CG
+
0.2TT
]

Keterangan:

* (PL): path length
* (CG): convergence generation
* (TT): turning times

Semakin kecil nilai:

[
F
]

maka performa algoritma semakin baik.

---

# 11. Parameter Optimal EPIACO

Hasil eksperimen paper menunjukkan parameter optimal:

| Parameter       | Nilai |
| --------------- | ----- |
| (\alpha)        | 0.5   |
| (\beta)         | 3     |
| (\gamma)        | 0.5   |
| (a_0)           | 8     |
| (\varepsilon_1) | 0.3   |
| (\rho(1))       | 0.4   |
| (\delta_0)      | 0.1   |

---

# 12. Pseudocode EPIACO

```text id="rfth2y"
Input:
    Grid map
    Start node
    Goal node
    Obstacle set
    Parameters

Initialize environment grid

Initialize adaptive initial pheromone

FOR Nc = 1 to Ncmax

    FOR each ant k = 1 to K

        Place ant at start node

        Initialize tabu table

        WHILE ant has not reached goal

            Calculate heuristic value

            Calculate target direction angle

            Calculate obstacle avoidance factor

            Calculate transition probability

            Calculate adaptive threshold q0

            Generate random number q

            IF q ≤ q0

                Select best node using argmax

            ELSE

                Select node using roulette wheel

            ENDIF

            Move ant to next node

            Update tabu table

        END WHILE

        Record:
            path length
            turning times
            best local path

    END FOR

    Update adaptive volatility factor

    Update pheromone

    Apply MAX-MIN pheromone constraint

    Save global best path

    Record best convergence generation

END FOR

Perform path smoothing

Calculate evaluation function

Output:
    optimal path
    best path length
    best turning times
    best convergence generation
    final fitness value
```
