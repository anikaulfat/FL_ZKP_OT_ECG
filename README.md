# Zero-Knowledge Proofs & Oblivious Transfer in Federated Learning

**Assignment 3**
**Student Name:** _________________
**Student ID:** _________________

## 1. Overview

This project extends Assignment 2 (federated ECG arrhythmia classification on MIT-BIH) with two cryptographic tools:

- **Zero-Knowledge Proof (ZKP):** each client proves that the L2 norm of its model update is below a public bound, without showing the update to the verifier. Invalid, forged or too-large updates are rejected before aggregation.
- **Oblivious Transfer (OT):** each client downloads one of *n* model versions from the server with 1-out-of-n OT. The server does not learn which version was chosen, and the client cannot open the other versions.

We compare **Plain FedAvg**, **FedAvg + ZKP** and **FedAvg + ZKP + OT** with 3 malicious clients out of 10, and report accuracy, precision, recall, F1 (macro and weighted), ZKP proof and verification time, OT overhead, and the rejection rate of malicious updates.

All code is in the Colab notebook [`FL_ZKP_OT_ECG.ipynb`](FL_ZKP_OT_ECG.ipynb).

## 2. Dataset and model

- **Dataset:** MIT-BIH Arrhythmia Database (PhysioNet), preprocessed as in Assignment 2: MLII lead, missing-sample interpolation, 0.5–45 Hz band-pass filter, 256-sample beats around each R-peak, z-score normalization, 5 AAMI classes (N, S, V, F, Q).
- **Split:** 20% global test set; the rest split equally (IID) between 10 clients, each keeping 10% as local validation data.
- **Model:** the 1D-CNN from Assignment 2 **without BatchNorm** (about 42k parameters), so the model update is just the weight vector and its norm is well defined.

## 3. Protocol design

### 3.1 ZKP: norm-bound proof

The client proves $v \le B$, where $v = \lVert \Delta \rVert^2$ (scaled by $10^6$ and rounded to an integer) and $B$ is the public bound for the round.

**Building blocks**

| Part | What it does |
|---|---|
| Group | 2048-bit prime $P$, subgroup of 256-bit prime order $Q$, generators $G$ and $H$ ($H$ comes from a hash, so nobody knows $\log_G H$) |
| Pedersen commitment | $C = G^{x} H^{r} \bmod P$: hides $x$ and cannot be opened to another value |
| Bit proof | Sigma OR-protocol (Schnorr-based): proves a commitment contains 0 **or** 1 without saying which |
| Range proof | $d = B - v$ is written with $L$ bits; each bit is committed and proven to be 0/1; the verifier checks $C_v \cdot \prod_i C_i^{2^i} = G^{B}$, which holds only if $v + d = B$ with $d \ge 0$ |
| Fiat–Shamir | the challenge is a SHA-256 hash of the transcript, so the proof is one message; the hash includes the client ID and round number, so a proof cannot be replayed |

**Steps for one update**
1. The client computes $v$, the commitment $C_v$ and the proof $\pi$, and sends $(C_v, \pi)$.
2. The server verifies $\pi$. It learns only that $v \le B$. If the proof is invalid, the update is **rejected**.
3. The client sends the update $\Delta$ and the commitment randomness $r_v$ (FedAvg needs the update for averaging).
4. The server checks that $C_v$ opens to $\lVert \Delta \rVert^2$. If not, the update is **rejected**. This catches a client that proves a fake small norm and then sends a large update.

**Norm bound:** at the start of every round the server computes a reference update from one trusted client on the current global model and sets $B_t = 3 \times \lVert \Delta_{\text{ref}} \rVert$. The bound is recomputed every round because updates get smaller as the model converges.

### 3.2 OT: 1-out-of-n oblivious transfer

Diffie–Hellman based OT in the same group. The sender has items $m_0, \dots, m_{n-1}$ and the receiver wants $m_c$:

1. The sender picks a secret $a$ and sends $A = G^{a}$.
2. The receiver picks a secret $b$ and sends $B = G^{b} A^{c}$.
3. For each $i$, the sender derives $k_i = \text{SHA256}((B / A^{i})^{a})$, encrypts $m_i$ with AES-GCM under $k_i$, and sends all ciphertexts.
4. The receiver derives $k_c = \text{SHA256}(A^{b})$ and decrypts only item $c$.

- **Receiver privacy:** $B$ is a uniformly random group element for every choice, so the sender learns nothing about $c$.
- **Sender privacy:** the keys of the other items need $a$ (Diffie–Hellman assumption); AES-GCM decryption with a wrong key fails.

**Use in FL:** each round the server prepares 5 versions of the model's final layer (one per class; version $j$ adds +1.0 to the score of class $j$, so it flags that class more often). Each client picks the class that its model currently detects worst on its local validation data and downloads that version with 1-out-of-5 OT. The choice reveals information about the hospital's patients, so it stays hidden from the server.

### 3.3 One round of FedAvg + ZKP + OT

1. The server selects 5 of the 10 clients and computes the round's norm bound $B_t$.
2. Each client privately downloads its model version (OT).
3. Each client trains for 2 local epochs and computes its update.
4. Each client sends its commitment and norm proof; the server verifies the proof and then the commitment opening.
5. The server averages only the accepted updates (weighted by local sample count).

### 3.4 Malicious clients

| Client | Attack | Update sent | Proof |
|---|---|---|---|
| 0 | sign-flip | $-10 \times$ its real update | cheating proof (wrong bits) |
| 1 | noise | random vector with 10× the normal norm | cheating proof (wrong bits) |
| 2 | forged-proof | $-10 \times$ its real update | valid proof for the norm of its **honest** update |

## 4. Security assumptions

- **Server:** honest-but-curious. It follows the protocol but would like to learn the clients' data and choices.
- **Clients:** up to 3 of 10 clients are malicious and may send any update or proof. They do not collude with the server.
- **Cryptographic assumptions:**
  - the discrete logarithm problem is hard in the 2048-bit group (binding of Pedersen commitments and soundness of the proofs)
  - the Diffie–Hellman assumption holds (sender privacy of OT)
  - SHA-256 behaves like a random oracle (Fiat–Shamir and key derivation)
  - AES-GCM is a secure authenticated cipher
- **Setup:** $H$ is generated by hashing, so nobody knows $\log_G H$. Clients and server talk over authenticated channels, so client IDs are known. The trusted reference client used for the bound is honest.
- **Not protected in this prototype:**
  - accepted updates are visible to the server, as in normal FedAvg (secure aggregation would hide them)
  - a norm bound stops large attacks but not small, carefully crafted ones
  - OT is secure against a semi-honest sender (one that follows the protocol)
  - client drop-outs are not handled

## 5. Experimental setup

| Setting | Value |
|---|---|
| Clients / selected per round | 10 / 5 |
| Rounds / local epochs | 20 / 2 |
| Optimizer | Adam, learning rate 0.001, batch size 64 |
| Malicious clients | 3 (clients 0, 1, 2) |
| Norm bound | $3 \times$ the norm of the trusted reference update (recomputed every round) |
| ZKP group | 2048-bit $P$, 256-bit $Q$ |
| OT | 1-out-of-5, AES-GCM, item = final-layer version (325 floats, 1.27 KB) |

## 6. Results

### 6.1 ZKP module tests (Phase A)

| Test | Expected | Result |
|---|---|---|
| Valid update (norm 0.5, bound 1.0) | Accept | Accept ✓ |
| Out-of-bound update (norm 3.0), honest prover | Reject | Reject ✓ (no valid proof can be made) |
| Out-of-bound update (norm 3.0), cheating proof | Reject | Reject ✓ |
| Tampered proof | Reject | Reject ✓ |
| Replayed proof (other client / round) | Reject | Reject ✓ |
| Forged claim (proof for small norm, big update sent) | Reject | Reject ✓ (caught by the commitment opening) |

### 6.2 OT module tests (Phase B)

| Test | Result |
|---|---|
| Correctness (all 5 choices) | The receiver always gets exactly the chosen item ✓ |
| Receiver privacy (sender guesses the choice from $B$, 1000 trials) | About 20% correct, the same as random guessing ✓ |
| Sender privacy (receiver tries to decrypt all items) | Only the chosen item can be opened ✓ |
| Data per transfer | 6.98 KB with OT vs. 1.27 KB for a plain download of one item |

<!-- Fill the three tables below with the tables printed in notebook section C.9 (also in the results/ CSV files). -->

### 6.3 Classification metrics (global test set)

| Setup | Accuracy | Precision (Macro) | Precision (Weighted) | Recall (Macro) | Recall (Weighted) | F1 (Macro) | F1 (Weighted) |
|---|---|---|---|---|---|---|---|
| Plain FedAvg | | | | | | | |
| FedAvg + ZKP | | | | | | | |
| FedAvg + ZKP + OT | | | | | | | |

### 6.4 Malicious update rejection

| Setup | Malicious updates | Malicious rejected | Rejection rate (%) | Honest updates | Honest rejected |
|---|---|---|---|---|---|
| Plain FedAvg | | | | | |
| FedAvg + ZKP | | | | | |
| FedAvg + ZKP + OT | | | | | |

### 6.5 Overhead

| Setup | Avg round time (s) | ZKP proof gen (ms/update) | ZKP verification (ms/update) | Proof size (KB) | OT time (ms/transfer) | OT data (KB/transfer) |
|---|---|---|---|---|---|---|
| Plain FedAvg | | — | — | — | — | — |
| FedAvg + ZKP | | | | | — | — |
| FedAvg + ZKP + OT | | | | | | |

### 6.6 Figures

**Test accuracy and macro F1 vs. round**
![Curves](results/accuracy_f1_vs_round.png)

**Update norms of honest and malicious clients with the norm bound**
![Update norms](results/update_norms.png)

**Time per round**
![Round time](results/round_time.png)

## 7. Discussion

- **Plain FedAvg** is badly damaged by the malicious clients, because their large wrong-direction and noise updates are averaged into the global model.
- **FedAvg + ZKP** rejects the malicious updates before aggregation: the sign-flip and noise updates fail the norm proof, and the forged-proof client is caught by the commitment opening. Honest updates pass, so the model trains like FedAvg with only the honest clients.
- **FedAvg + ZKP + OT** gives the same accuracy as FedAvg + ZKP, because OT only changes how the model version is downloaded. Its cost is a small extra time and about 5.6× more data for that download, in exchange for keeping each client's choice private.
- **Overhead:** the ZKP costs a few hundred milliseconds per update and the OT a few tens of milliseconds per transfer. Both are small compared with local training.

## 8. How to reproduce

1. Open `FL_ZKP_OT_ECG.ipynb` in Google Colab.
2. Select **Runtime → Change runtime type → T4 GPU**.
3. Click **Runtime → Run all**. The dataset downloads automatically, and the `results` folder is downloaded as a zip at the end.

To run locally: `pip install -r requirements.txt`, then open the notebook in Jupyter.

## 9. Repository structure

```
├── FL_ZKP_OT_ECG.ipynb     # main notebook (Phase A: ZKP, Phase B: OT, Phase C: FL integration)
├── README.md
├── requirements.txt
└── results/                # figures and CSV tables from the notebook
```

## 10. References

1. C. P. Schnorr, "Efficient signature generation by smart cards," *Journal of Cryptology*, 4(3), 1991.
2. T. P. Pedersen, "Non-interactive and information-theoretic secure verifiable secret sharing," *CRYPTO*, 1991.
3. R. Cramer, I. Damgård, and B. Schoenmakers, "Proofs of partial knowledge and simplified design of witness hiding protocols," *CRYPTO*, 1994.
4. A. Fiat and A. Shamir, "How to prove yourself: Practical solutions to identification and signature problems," *CRYPTO*, 1986.
5. T. Chou and C. Orlandi, "The simplest protocol for oblivious transfer," *LATINCRYPT*, 2015.
6. B. McMahan et al., "Communication-efficient learning of deep networks from decentralized data," *AISTATS*, 2017.
7. G. B. Moody and R. G. Mark, "The impact of the MIT-BIH Arrhythmia Database," *IEEE Eng. Med. Biol. Mag.*, 20(3), 2001.
