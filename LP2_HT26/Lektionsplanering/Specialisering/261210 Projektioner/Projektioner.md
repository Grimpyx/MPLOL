
## Agenda
1. Hej
2. Skärning - fördjupning
3. Normering av vektorer
4. Projektioner
5. Ortogonal projektion
6. Tillämpning: Arbete
7. Hejdå 11:35

## Skärning - fördjupning
Diskutera bordsvis i ca 3 minuter.
> ***
> $\text{Uppgift:}$
>
> Bestäm ekvationen för skärningen mellan sfären $S$ och planet $\pi_1$.
> $$\begin{aligned}
\text{Sfär } S & \text{: } \quad x^2+y^2+z^2=1 \\
\text{Plan } \pi_1 & \text{: } \quad 2\sqrt2x+y=0
\end{aligned}$$
>
> $\text{Lösning:}$
> 
> Skärningen beskrivs av systemet ekvationer som i sin tur beskriver alla gemensamma punkter för $S$ och $\pi_1$.
>
> Vad förväntar vi oss för skärning? Om det var två plan som skärde varandra så hade vi fått en rät linje. Vad får vi här?
>
> ![alt text](image-6.png)
>
> Vi börjar med att ställa upp ett ekvationssystem som vanligt.
>
> $$\begin{cases}x^2+y^2+z^2=1 \\ 2\sqrt2x+y=0\end{cases} \quad \Rightarrow \quad \begin{cases}x^2+y^2+z^2=1 \\ y=-2\sqrt2x\end{cases}$$
>
> Vi lägger in ekvation $(2)$ i ekvation $(1)$.
> $$x^2+8x^2+z^2=1 \Rightarrow 9x^2+z^2=1$$
>
> $$\begin{cases}9x^2+z^2=1 \\ y=-2\sqrt2x\end{cases}$$
>
> Vad är detta?
> Första ekvationen beskriver en ellips som sträcker sig ut längs y.
> Andra fungerar som en begränsning. Så i ord kan vi tolka ekvationerna tillsammans som "En ellips som sträcker ut sig längs y-axeln, fast där alla y är begränsade.
>
> ![alt text](image-5.png)
>
> För att gå vidare använder vi ett variabelbyte. I enhetscirkeln gäller $x=\cos(v)$ och $y=\sin(v)$. Vi gör en liknande grej.
>
> $$\begin{aligned}
9x^2+z^2=1 \\
(3x)^2+z^2=1 \\
\end{aligned} $$
>
> Ser ni trigonometriska ettan?
>
> $$\begin{cases}
3x=\cos(v)\Rightarrow x=\frac{\cos(v)}{3} \\
y=-2\sqrt2x=-\frac{2\sqrt2}{3}\cos(v) \\
z=\sin(v) \end{cases}$$
>
> $$\begin{cases}
x=\frac{\cos(v)}{3} \\
y=-\frac{2\sqrt2}{3}\cos(v) \\
z=\sin(v) \end{cases} \quad t \in [0,2\pi)$$
> ***

## Normering
Vad är en normerad vektor? Det är en vektor med längden $1$ och vi brukar benämna en normerad vektor som "v-hatt" och det skrivs $\^v$. En normerad vektor är alltid en enhetsvektor.

För att normera en vektor, så behöver vi alltså "förkorta" den med dess längd

$$\^v=\frac{\vec{v}}{|\vec{v}|} = \frac{1}{|\vec{v}|}\vec{v}$$

Detta visar också intuitivt att en vektor är en längd gånger en riktning.

$$\vec{v}=|\vec{v}|\^v$$

> $\text{Exempel:}$
> 
> $$\vec{v}=\begin{bmatrix}4\\3\end{bmatrix} \Rightarrow \^v=\frac{1}{\sqrt{4^2+3^2}} \cdot \begin{bmatrix}4\\3\end{bmatrix}=\frac{1}{5}\begin{bmatrix}4\\3\end{bmatrix}$$
>
> $$\text{eller } \^v=\begin{bmatrix}^4/_5\\^3/_5\end{bmatrix}=\begin{bmatrix}0.8\\0.6\end{bmatrix}$$

## Projektioner
Vad är egentligen en projektion? Projektion av en vektor på en linje kan ses som en skugga. Beroende på vart ljuskällan sitter så förändras skuggan.

![alt text](image-2.png)

Vi ska prata om just den *ortogonala projektionen*. Om vi tänker skugg-analogin så är det som om solens strålar går ortogonalt rätt ner på linjen.

![alt text](image-1.png)

En definition av den ortogonala projektionen i text:

$$\text{Proj}_{\vec{v}} \,\, \vec{u}:= \{\text{den del av }\vec{u}\text{ som går längs }\vec{v}\}$$

Men $\vec{v}$ är ju en vektor? Ja, det är så man brukar skriva det. $\vec{v}$ blir här riktningsvektor i linjens riktning.

Den ortogonala projektionen har en formel, men jag är för lat för att ge den till er. Ni får ta fram den själva. Hahaha.

> EPA:
> $\text{a)}$ Formulera ett uttryck för $|\vec{w}|$.
> ![alt text](image.png)
> $\text{b)}$ Skriv om uttrycket för $|\vec{w}|$ *utan* trigonometri.
> $\text{c)}$ Formulera ett uttryck för $\vec{w}$.

$$|\vec{w}|=|\vec{a}|\cos(\alpha)=\frac{|\vec{a}||\vec{v}|\cos(\alpha)}{|\vec{v}|}=\frac{\vec{a}\cdot \vec{v}}{|\vec{v}|} \text{ (omm } |\alpha| \le 90^\circ)$$

$\vec{w}$ har samma riktning som $\vec{v}$. Alltså

$$\^{w} = \^{v} = \frac{\vec{v}}{|\vec{v}|}$$

$$\vec{w}=|\vec{w}|\^{w}=\frac{\vec{a}\cdot \vec{v}}{|\vec{v}|}\frac{\vec{v}}{|\vec{v}|}=\frac{\vec{a}\cdot \vec{v}}{|\vec{v}|^2}\vec{v}$$

## Tillämpning: Arbete
PA?

![alt text](image-3.png)

Ett annat sätt att tänka på (Kanske skippar?? Tar det som exit ticket?)

![alt text](image-4.png)

## Uppgifter
s.188
> Beräkna $\text{Proj}_{\vec{v}}(\vec{u})$ för  $\vec{u}=\begin{bmatrix}1\\2\end{bmatrix}$ och $\vec{v}=\begin{bmatrix}3\\4\end{bmatrix}$

> Beräkna $\text{Proj}_{\vec{u}}(\vec{v})$ 

> Beräkna $\text{Proj}_{\vec{u}}(\vec{u})$ 

> Dela upp $\vec{a}=\begin{bmatrix}4\\5\end{bmatrix}$ i komposanter där ena komposanten går i riktningen $\^r=\begin{bmatrix}^1/_{\sqrt2} \\ ^1/_{\sqrt2}\end{bmatrix}$

> Beräkna projektionen av $\vec{w}=\begin{bmatrix}4\\5\end{bmatrix}$ på planet $x+2y+3z=0$

> Vad är skärningen mellan $x^2+y^2=1$ och $x+y+z=0$

> Beskriv en spiral (en skruvad linje) på parameterform, alltså varje koordinat som funktion av $t$:
>
> $\begin{cases}x=?\\y=?\\z=?\end{cases}$


