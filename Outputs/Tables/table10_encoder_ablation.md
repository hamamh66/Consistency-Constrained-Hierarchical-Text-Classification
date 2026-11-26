| Encoder           | Variant                           | hF1          | invalid paths (%)   |   full minus variant (pp) |   paired t |       p |
|:------------------|:----------------------------------|:-------------|:--------------------|--------------------------:|-----------:|--------:|
| all-mpnet-base-v2 | full framework                    | 70.18 ± 0.70 | 0.00 ± 0.00         |                           |            |         |
| all-mpnet-base-v2 | without discovery                 | 67.80 ± 0.72 | 0.00 ± 0.00         |                      2.38 |      36.08 | 3.5e-06 |
| all-mpnet-base-v2 | without consistency decoding      | 67.00 ± 0.71 | 21.81 ± 0.60        |                      3.18 |      65.48 | 3.3e-07 |
| all-mpnet-base-v2 | embedding appended, no clustering | 73.19 ± 0.60 | 0.00 ± 0.00         |                     -3.01 |     -30.61 | 6.8e-06 |
| all-MiniLM-L6-v2  | full framework                    | 69.08 ± 0.65 | 0.00 ± 0.00         |                           |            |         |
| all-MiniLM-L6-v2  | without discovery                 | 67.80 ± 0.72 | 0.00 ± 0.00         |                      1.28 |      19.49 | 4.1e-05 |
| all-MiniLM-L6-v2  | without consistency decoding      | 65.60 ± 0.68 | 23.18 ± 0.71        |                      3.48 |      40.24 | 2.3e-06 |
| all-MiniLM-L6-v2  | embedding appended, no clustering | 71.19 ± 0.51 | 0.00 ± 0.00         |                     -2.11 |     -27.2  | 1.1e-05 |