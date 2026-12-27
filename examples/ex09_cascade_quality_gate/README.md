<div align="center">
  <img src="../../public/assets/lockup/lockup-horizontal-dark.png" alt="ex09 - cascade_quality_gate" width="100%" />
</div>

<div align="center">

# ex09 - cascade_quality_gate

</div>

<div align="center">
  `runtime.Cascade`: prueba modelos baratos; escala si la respuesta es corta.
</div>

<div align="center">
  <a href="../../src/">source</a> · <a href="../../tests/">tests</a> · <a href="../../docs/">docs</a> · <a href="../">examples</a>
</div>

<br />

<div align="center">
  <a href="https://skillicons.dev"><img src="https://skillicons.dev/icons?i=py,ts,react,nextjs,git&amp;theme=dark" alt="Python · TypeScript · React · Next.js · Git" /></a>
</div>

---

<div align="center">

## 🎯 Purpose

</div>

- `Cascade(nodes=..., acceptance=fn)` itera hasta que `fn(output)` es `True`.
- Primer nodo rechazado -> probar el siguiente; el primero aceptado gana.
- `acceptance` es callable sincrona o async.

<div align="center">

## 🚀 Development setup

</div>

```bash
CASSETTE_PATH=examples/ex09_cascade_quality_gate/cassette.jsonl \
  python -m examples.ex09_cascade_quality_gate.main
```

<div align="center">

## ✅ Expected output

</div>

The example prints its execution result. The exact output depends on the selected provider and input; see [`main.py`](main.py) for the result handling.

<div align="center">

## 📚 Documentation

</div>

- [Example implementation](main.py)
- [Examples catalog](../README.md)
