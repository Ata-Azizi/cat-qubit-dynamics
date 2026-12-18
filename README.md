# Cat qubit dynamics and bias preserving gates

> [!NOTE]
> Code rewritten and cleaned up in December 2026. AI assistance was used for code cleanup, debugging, and refinement of the notebook's Markdown documentation.

Lindblad simulations of a dissipatively stabilized cat qubit with QuTiP,

$$\dot\rho = -i[H,\rho] + \kappa_2 D[a^2-\alpha^2]\rho + \kappa_1 D[a]\rho + \kappa_\phi D[a^\dagger a]\rho ,$$

and a comparison with the Alice & Bob local emulator. Follows [cat-qubit-noise-bias](https://github.com/Ata-Azizi/cat-qubit-noise-bias), which got the rates from the Liouvillian spectrum; here the focus is on the time dynamics, the logical channel and gates.

Notebook: [`cat_qubit_dynamics.ipynb`](cat_qubit_dynamics.ipynb) (saved with outputs).

## What it does

- Cat formation from vacuum under two photon pumping (Wigner snapshots, photon number, parity).
- Effective logical channel: four logical input states, projection onto the code space, Pauli transfer matrix, Pauli twirl to $p_X, p_Y, p_Z$, plus leakage.
- Zeno $Z(\pi/2)$ gate with a weak drive $\epsilon(a + a^\dagger)$, $\theta = 4\alpha\epsilon T$.
- $X$ gate by rotating the pump phase by $\pi$, with and without the compensating Hamiltonian $(\pi/T)\,a^\dagger a$.
- Checks: trace, hermiticity, positivity, Fock cutoff ($N = 30$ vs $40$).
- `EMU:1Q:LESCANNE_2020` from `qiskit-alice-bob-provider`: bit flip and phase flip times vs mean photon number.

## Results ($|\alpha|^2 = 4$, $\kappa_2 = 1$, $\kappa_1 = \kappa_\phi = 10^{-3}$)

- Idle: $p_Z$ matches $\frac12(1 - e^{-2\kappa_1|\alpha|^2 T})$ to within 1%; bit flip rate from the slope of $p_X$ is about $1.1\times10^{-6}\,\kappa_2$.
- Zeno $Z(\pi/2)$: extra phase flips over idling fall from $4.6\times10^{-3}$ ($T = 2$) to $1.5\times10^{-4}$ ($T = 50$); $p_X$ stays close to the idle value.
- $X$ gate with the compensating Hamiltonian: same errors as idling. Without it: $p_X + p_Y$ from 0.11 ($T = 2$) to $6\times10^{-4}$ ($T = 50$), leakage from 0.21 to $6\times10^{-4}$.
- Emulator: $T_Z\bar n \approx 3.6$ to $3.8$ µs for $\bar n \geq 2$; $T_X$ grows from 39 µs ($\bar n = 1$) to 475 µs ($\bar n = 3$), then saturates near 1 ms.
- Fock cutoff $N = 30 \to 40$ changes the channel by less than $10^{-6}$.

## Running it

```
pip install qutip qiskit qiskit-alice-bob-provider scipy numpy matplotlib jupyter
jupyter notebook cat_qubit_dynamics.ipynb
```

About one minute. Tested with `qiskit-alice-bob-provider` 3.11.1 (local provider only, no API key needed).

## Limitations

- Single mode only; no two qubit gates (CNOT needs two modes and a much larger Hilbert space).
- The logical basis uses the bare $\alpha$; with $\kappa_1 \neq 0$ the cat shrinks slightly, which gives a constant offset of about $7\times10^{-5}$ in $p_X$ and $p_Y$.
- No thermal noise or Kerr terms, so nothing limits $T_X$ in the QuTiP model, unlike the emulator.
- Emulator times come from fits with SPAM offset, 4000 shots per point.

## References

- M. Mirrahimi et al., *Dynamically protected cat-qubits: a new paradigm for universal quantum computation*, New J. Phys. 16, 045014 (2014). [arXiv:1312.2017](https://arxiv.org/abs/1312.2017)
- J. Guillaud, M. Mirrahimi, *Repetition cat qubits for fault-tolerant quantum computation*, Phys. Rev. X 9, 041053 (2019). [arXiv:1904.09474](https://arxiv.org/abs/1904.09474)
- R. Lescanne et al., *Exponential suppression of bit-flips in a qubit encoded in an oscillator*, Nat. Phys. 16, 509 (2020). [arXiv:1907.11729](https://arxiv.org/abs/1907.11729)
