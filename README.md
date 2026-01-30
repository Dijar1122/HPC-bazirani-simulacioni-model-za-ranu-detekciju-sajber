Ovaj projekat predstavlja HPC-bazirani simulacioni model za ranu detekciju sajber napada u distribuiranim mrežnim sistemima. Fokus sistema nije na klasifikaciji konkretnih tipova napada, već na prepoznavanju ranih anomalija u mrežnom saobraćaju korišćenjem statističkih indikatora i paralelne obrade podataka.

Model koristi UNSW-NB15 skup podataka i omogućava interaktivnu vizuelnu analizu rezultata kroz web dashboard.
## Korišćeni skup podataka

Projekat koristi **UNSW-NB15** dataset za analizu mrežnog saobraćaja i detekciju anomalija.
Skup podataka mora biti smješten u folder `data/` unutar projekta.

---
Link za dataset:[https://www.kaggle.com/datasets/manasi197/unsw-nb15-training-set ](https://www.kaggle.com/code/getanmolgupta01/unsw-nb15-cybersecurity-threat-detection-ann/input)

## Pokretanje projekta

### 1. Aktivacija virtualnog okruženja

Iz root foldera projekta:

```bash
cd cyber-dashboard
source venv/bin/activate
## Pokretanje backend analize

Backend dio projekta zadužen je za statističku analizu mrežnog saobraćaja i ranu detekciju anomalija.  
Izvršavanjem ove faze vrši se obrada UNSW-NB15 skupa podataka i generišu se rezultati analize.

```bash
cd backend
python3 analysis.py

streamlit run frontend/app.py

http://localhost:8501
Metodologija
Rana detekcija anomalija zasniva se na statističkoj analizi mrežnog saobraćaja i praćenju:
srednje vrijednosti (mean)
varijanse i standardne devijacije (std)
Adaptivni prag za detekciju anomalija definiše se kao:
mean + k · std
Cilj ovog pristupa je identifikacija suptilnih odstupanja u ranim fazama sajber napada, prije njihove eskalacije i pojave očiglednih simptoma napada.
Korišćene tehnologije
Python 3
Pandas, NumPy
Streamlit (frontend)
UNSW-NB15 dataset
HPC koncepti i paralelna obrada podataka
Napomena
Projekat je razvijen u akademske i istraživačke svrhe kao dio kurseva
Napredne baze podataka i Paralelno programiranje, sa ciljem demonstracije primjene HPC pristupa u oblasti sajber bezbjednosti.
Autor
Studenti:
Dijar Mujalović
Nurudin Tivari
