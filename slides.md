---
theme: default
---

# Case 1: `\begin{aligned}` on opening `$$` line (fails to render)

$$\begin{aligned}
a &= 1 \\
b &= 2
\end{aligned}$$

---

# Case 2: Formula on opening `$$` line (silently drops `x = 1`)

$$ x = 1
+ 2
$$

---

# Control: newline after `$$` (works)

$$
\begin{aligned}
a &= 1 \\
b &= 2
\end{aligned}
$$