Ovaj projekat predstavlja HPC-bazirani simulacioni model za ranu detekciju sajber napada u distribuiranim mrežnim sistemima. Fokus sistema nije na klasifikaciji konkretnih tipova napada, već na prepoznavanju ranih anomalija u mrežnom saobraćaju korišćenjem statističkih indikatora i paralelne obrade podataka.

Model koristi UNSW-NB15 skup podataka i omogućava interaktivnu vizuelnu analizu rezultata kroz web dashboard.
## Korišćeni skup podataka

Projekat koristi **UNSW-NB15** dataset za analizu mrežnog saobraćaja i detekciju anomalija.
Skup podataka mora biti smješten u folder `data/` unutar projekta.

---

## Pokretanje projekta

### 1. Aktivacija virtualnog okruženja

Iz root foldera projekta:

```bash
cd cyber-dashboard
source venv/bin/activate
2. Pokretanje backend analize
Backend dio projekta vrši statističku analizu i ranu detekciju anomalija:
cd backend
python3 analysis.py
Rezultati analize se generišu u folderu outputs/.
3. Pokretanje interaktivnog dashboarda
Dashboard omogućava vizuelni prikaz anomalija i statističkih indikatora:
cd ..
streamlit run frontend/app.py
Aplikacija se otvara u web browseru na adresi:
http://localhost:8501
Metodologija
Rana detekcija anomalija zasniva se na:
praćenju srednje vrijednosti mrežnog saobraćaja
varijansi i standardne devijacije
adaptivnom pragu definisanom kao:
mean + k · std
Cilj je identifikacija suptilnih odstupanja u ranim fazama sajber napada, prije njihove eskalacije.
Tehnologije
Python 3
Pandas, NumPy
Streamlit (frontend)
UNSW-NB15 dataset
HPC koncepti i paralelna obrada podataka
Napomena
Projekat je razvijen u akademske i istraživačke svrhe kao dio kursa Napredne baze podataka / Paralelno programiranje, sa ciljem demonstracije HPC pristupa u oblasti sajber bezbjednosti.
Autor
Studenti:
Dijar Mujalović
Nurudin Tivari
