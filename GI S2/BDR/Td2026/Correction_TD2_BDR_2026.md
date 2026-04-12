# Correction TD2 BDR 2025-2026

## Donnees (resume)

Relations donnees dans l'enonce :

- `Station(NomSt, Capacite, Lieu, Region, Tarif)`
- `Activite(IdAct, Libelle)`
- `Propose(NomSt, IdAct, Prix)`
- `Client(IdCli, NomCli, PrenomCli, Ville)`
- `Sejour(IdCli, NomSt, Date, NbPlace)`

---

## 1) Schema de la base deduit

### Clés primaires

- `Station`: `NomSt`
- `Activite`: `IdAct`
- `Client`: `IdCli`
- `Propose`: `(NomSt, IdAct)`
- `Sejour`: `(IdCli, NomSt, Date)`

### Clés etrangeres

- `Propose.NomSt -> Station.NomSt`
- `Propose.IdAct -> Activite.IdAct`
- `Sejour.IdCli -> Client.IdCli`
- `Sejour.NomSt -> Station.NomSt`

---

## 2) Arite + cardinalite des expressions R1..R6

Notation utilisee (meme convention que le cours):

- cercle a gauche (jointure externe gauche) : `⟕`
- cercle au milieu (jointure externe totale) : `⟗`
- cercle a droite (jointure externe droite) : `⟖`
- sans cercle (jointure naturelle/interne) : `⋈`

### a) `R1 = Client ⟗ Sejour {Client.IdCli = Sejour.IdCli}`

- Arite = `4 + 4 = 8`
- Cardinalite = `9`

Justification:

- 8 tuples de `Sejour` correspondent a des clients existants (`IdCli` 1,2,3)
- le client `IdCli=4` n'a aucun sejour, il est garde par la jointure externe totale

### b) `R2 = Activite ⟗ Propose {Activite.IdAct != Propose.IdAct}`

- Arite = `2 + 3 = 5`
- Cardinalite = `20`

Justification rapide:

- produit cartesien: `5 x 5 = 25`
- paires exclues par `=`: 5 paires
- donc `25 - 5 = 20`
- aucune ligne isolee supplementaire via externe totale (tout tuple matche au moins une fois)

### c) `R3 = Propose ⟗ Activite {Activite.IdAct != Propose.IdAct}`

- Arite = `3 + 2 = 5`
- Cardinalite = `20`

(Meme logique que R2.)

### d) `R4 = Sejour ⟕ Propose {Propose.NomSt = Sejour.NomSt}`

- Arite = `4 + 3 = 7`
- Cardinalite = `13`

Justification:

- correspondances internes par station: `12`
- `Sejour` contient `Tafrante` sans proposition d'activite, donc +1 garde par externe gauche

### e) `R5 = Propose ⟕ Sejour {Propose.NomSt = Sejour.NomSt}`

- Arite = `3 + 4 = 7`
- Cardinalite = `12`

Justification:

- toutes les stations de `Propose` ont au moins un sejour
- donc externe gauche = jointure interne ici

### f) `R6 = Activite ⋈ Propose ⋈ Station`

- Arite = `8` (jointures naturelles sur `IdAct` puis `NomSt`)
- Cardinalite = `5`

Justification:

- `Propose` a 5 lignes
- chaque `IdAct` reference existe dans `Activite`
- chaque `NomSt` reference existe dans `Station`

---

## 3) Algebre relationnelle des requetes (Q3 a Q17)

### 3) Afficher les stations de la region "Marrakech-Safi"

`π_{NomSt}(σ_{Region='Marrakech-Safi'}(Station))`

### 4) Afficher les stations des regions "Marrakech-Safi" et "Orientale"

`π_{NomSt}(σ_{Region='Marrakech-Safi' OR Region='Orientale'}(Station))`

### 5) Afficher les noms et prenoms des clients

`π_{NomCli, PrenomCli}(Client)`

### 6) Afficher les stations de la region "Fes-Mekness" dont les tarifs > 500

`π_{NomSt}(σ_{Region='Fes-Mekness' AND Tarif>500}(Station))`

### 7) Afficher les clients (IdCli, NomCli, PrenomCli) ayant visite les stations de la region "Orientale"

`π_{Client.IdCli, Client.NomCli, Client.PrenomCli}( Client ⋈_{Client.IdCli=Sejour.IdCli} ( Sejour ⋈_{Sejour.NomSt=Station.NomSt} σ_{Region='Orientale'}(Station) ) )`

### 8) Afficher les clients (IdCli, NomCli, PrenomCli) n'ayant jamais visite les stations de la region "Orientale"

`π_{IdCli,NomCli,PrenomCli}(Client) - π_{Client.IdCli, Client.NomCli, Client.PrenomCli}( Client ⋈_{Client.IdCli=Sejour.IdCli} ( Sejour ⋈_{Sejour.NomSt=Station.NomSt} σ_{Region='Orientale'}(Station) ) )`

### 9) Afficher les clients et leurs sejours

`π_{Client.IdCli, NomCli, PrenomCli, Sejour.NomSt, Date, NbPlace}(Client ⋈_{Client.IdCli=Sejour.IdCli} Sejour)`

### 10) Afficher les clients (IdCli, NomCli, PrenomCli) qui sont alles dans toutes les stations

- `R1 = π_{IdCli,NomSt}(Sejour)`
- `R2 = π_{NomSt}(Station)`
- `R3 = R1 ÷ R2`
- Resultat: `π_{IdCli,NomCli,PrenomCli}(Client ⋈_{Client.IdCli=R3.IdCli} R3)`

### 11) Afficher les stations (NomSt, Capacite, Tarif) qui ne proposent aucune activite

`π_{NomSt,Capacite,Tarif}(Station) - π_{NomSt,Capacite,Tarif}(Station ⋈_{Station.NomSt=Propose.NomSt} Propose)`

### 12) Afficher les clients (IdCli, NomCli, PrenomCli) n'ayant jamais visite une station

`π_{IdCli,NomCli,PrenomCli}(Client) - π_{Client.IdCli,Client.NomCli,Client.PrenomCli}(Client ⋈_{Client.IdCli=Sejour.IdCli} Sejour)`

### 13) Afficher les activites (IdAct, Libelle) proposees par les stations

`π_{Activite.IdAct, Libelle}(Activite ⋈_{Activite.IdAct=Propose.IdAct} Propose)`

### 14) Afficher les activites (IdAct, Libelle) non proposees par les stations

`π_{IdAct,Libelle}(Activite) - π_{Activite.IdAct,Libelle}(Activite ⋈_{Activite.IdAct=Propose.IdAct} Propose)`

### 15) Afficher les clients (IdCli, NomCli, PrenomCli) habitant dans la meme ville que le client "Filali"

- `F = σ_{NomCli='Filali'}(Client)`
- `V = π_{Ville}(F)`
- `R = π_{IdCli,NomCli,PrenomCli}(σ_{Client.Ville=V.Ville}(Client × V))`
- Si on veut exclure Filali lui-meme:
  - `R - π_{IdCli,NomCli,PrenomCli}(F)`

### 16) Afficher les noms des stations dans la meme region que "Souiria" et dont le tarif est inferieur a celui de "Souiria"

- `S = σ_{NomSt='Souiria'}(Station)`
- `RS = π_{Region,Tarif}(S)`
- `R = σ_{Station.Region=RS.Region AND Station.Tarif<RS.Tarif}(Station × RS)`
- Resultat: `π_{NomSt}(R)`

### 17) Afficher les clients (IdCli, NomCli, PrenomCli) qui portent le meme prenom

- `C1 = ρ_{C1}(Client)`
- `C2 = ρ_{C2}(Client)`
- `R = σ_{C1.PrenomCli=C2.PrenomCli AND C1.IdCli<>C2.IdCli}(C1 × C2)`
- Resultat (sans perte):
  - `π_{C1.IdCli,C1.NomCli,C1.PrenomCli}(R) ∪ π_{C2.IdCli,C2.NomCli,C2.PrenomCli}(R)`

---

## Version avec jointures externes

Cette version repond a la meme logique metier, mais en exploitant les jointures externes + filtre des non-correspondances.

### Q8) Clients n'ayant jamais visite les stations de la region "Orientale"

- `SO = π_{NomSt}(σ_{Region='Orientale'}(Station))`
- `VO = π_{IdCli}(Sejour ⋈_{Sejour.NomSt=SO.NomSt} SO)`
- `R = Client ⟕_{Client.IdCli=VO.IdCli} VO`
- Resultat:
  - `π_{Client.IdCli,Client.NomCli,Client.PrenomCli}(σ_{VO.IdCli IS NULL}(R))`

### Q11) Stations qui ne proposent aucune activite

- `R = Station ⟕_{Station.NomSt=Propose.NomSt} Propose`
- Resultat:
  - `π_{Station.NomSt,Station.Capacite,Station.Tarif}(σ_{Propose.NomSt IS NULL}(R))`

### Q12) Clients n'ayant jamais visite une station

- `R = Client ⟕_{Client.IdCli=Sejour.IdCli} Sejour`
- Resultat:
  - `π_{Client.IdCli,Client.NomCli,Client.PrenomCli}(σ_{Sejour.IdCli IS NULL}(R))`

### Q14) Activites non proposees par les stations

- `R = Activite ⟕_{Activite.IdAct=Propose.IdAct} Propose`
- Resultat:
  - `π_{Activite.IdAct,Activite.Libelle}(σ_{Propose.IdAct IS NULL}(R))`

---

## A retenir

- `÷` (division) sert aux requetes "dans toutes les ...".
- Pour "n'ayant jamais", on utilise souvent une difference d'ensembles.
- En auto-jointure, `ρ` (renommage) est indispensable.
- Toujours verifier le type de jointure (interne, externe gauche/droite/totale), car la cardinalite change.
