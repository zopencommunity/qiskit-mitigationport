# qiskit-mitigationport patches

None required: qiskit-mitigation 0.1.1 is pure Python (hatchling backend)
with dependencies already available on z/OS (qiskit, samplomatic, numpy,
scipy). Pinned to 0.1.1, the version required by qiskit-ibm-runtime.

The check phase exercises the toolbox import plus a real qiskit
StatevectorEstimator expectation-value computation on z/OS.
