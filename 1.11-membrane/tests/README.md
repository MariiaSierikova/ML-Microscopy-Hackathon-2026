# Tests

`app/verify_core.py` is the verification run for the measurement rule. It
re-measures the annotated images and compares the result with the stored
reference in `results/separation_ruleb.csv`, then runs seven perturbation
checks (G6): shifting the centreline by +/-25 and +/-50 nm, decimating it, and
thinning it, to show how much the number moves when the line is placed badly.

Run it from the repository root:

    LAMINA_DATA=/path/to/data PYTHONPATH=app:src python app/verify_core.py

It takes about 6 minutes on a laptop and writes a figure to
`results/figures_final/12_app_core.png`.
