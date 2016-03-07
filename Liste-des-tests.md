# Stage

### Model
- [x] Titre (techniquement obligatoire) absent
- [x] Objet entièrement rempli
- [x] Possède un type d'étape
- [x] Appartient à un seul voyage (obligatoire)

### Controller
[ ] **Show**

**Create**

- Validation : Création du "stage" et redirection vers la méthode show du voyage contenant le "stage"
	- [ ] Utilisateur connecté + Propre voyage (fonctionnel)
	- [ ] Utilisateur non connecté (refusé)

**Edit**

- Validation : Vérification des modifications apportées et redirection vers la méthode show du voyage contenant le "stage"
	- [ ] Utilisateur connecté + Propre voyage (fonctionnel)
	- [ ] Utilisateur connecté + Voyage de quelqu'un d'autre (refusé)
	- [ ] Utilisateur non connecté (refusé)

**Remove**

- Validation : Vérification de la suppression et redirection vers la méthode show du voyage contenant le "stage"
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


**Create**

- Validation : Nouveau voyage créé, redirection vers la méthode show du nouveau voyage
	- [ ] Utilisateur connecté + Propre voyage (fonctionnel)
	- [ ] Utilisateur non connecté (refusé)

**Edit**

- Validation : Modification au voyage apporté, redirection vers la méthode show du voyage
	- [ ] Utilisateur connecté + Propre voyage (fonctionnel)
	- [ ] Utilisateur connecté + Voyage de quelqu'un d'autre (refusé)
	- [ ] Utilisateur non connecté (refusé)

**Remove**

- Validation : Suppression du voyage, redirection vers la méthode index du contrôleur
	- [x] Utilisateur connecté + Propre voyage (fonctionnel)
	- [x] Utilisateur connecté + Voyage de quelqu'un d'autre (refusé)
	- [x] Utilisateur non connecté (refusé)