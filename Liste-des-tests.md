# Stage

### Model
- [x] Titre (techniquement obligatoire) absent
- [x] Objet entièrement rempli
- [x] Possède un type d'étape
- [x] Appartient à un seul voyage (obligatoire)

### Controller
- [ ] Show
- Create
	- [ ] Utilisateur connecté + Propre voyage (fonctionnel)
	- [ ] Utilisateur non connecté (refusé)
- Edit
	- [ ] Utilisateur connecté + Propre voyage (fonctionnel)
	- [ ] Utilisateur connecté + Voyage de quelqu'un d'autre (refusé)
	- [ ] Utilisateur non connecté (refusé)
- Remove
	- [ ] Utilisateur connecté + Propre voyage (fonctionnel)
	- [ ] Utilisateur connecté + Voyage de quelqu'un d'autre (refusé)
	- [ ] Utilisateur non connecté (refusé)

# StageType

### Model
- [x] Titre (obligatoire) absent
- [x] Icon (obligatoire) absente
- [x] Objet entièrement rempli 

# Trip 

### Model
- [x] Titre (obligatoire) absent
- [x] Description (obligatoire) absente 
- [x] Objet entièrement rempli 
- [x] Possède une liste d'étapes 
- [x] Appartient à un seul utilisateur
- [ ] Association "Titre de voyage+Utilisateur" (techniquement unique) créé deux fois

### Controller
- [ ] Show
- Create
	- [ ] Utilisateur connecté + Propre voyage (fonctionnel)
	- [ ] Utilisateur non connecté (refusé)
- Edit
	- [ ] Utilisateur connecté + Propre voyage (fonctionnel)
	- [ ] Utilisateur connecté + Voyage de quelqu'un d'autre (refusé)
	- [ ] Utilisateur non connecté (refusé)
- Remove
	- [ ] Utilisateur connecté + Propre voyage (fonctionnel)
	- [ ] Utilisateur connecté + Voyage de quelqu'un d'autre (refusé)
	- [ ] Utilisateur non connecté (refusé)