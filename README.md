# SmartPest – Détection intelligente des escargots ravageurs par IA

SmartPest est un système de protection des cultures qui combine la **vision par ordinateur**, un **robot embarqué** et une **application mobile**. Le robot détecte les escargots (ravageurs) grâce à un modèle **YOLOv8n**, et l'agriculteur reçoit une alerte en temps réel sur son téléphone.

> Projet de mémoire de Master STIC réalisé en incubateur, en équipe.

![Exemples de détections du modèle YOLOv8n](docs/yolo_detections.jpg)

## Fonctionnalités
- **Détection d'escargots** sur images par un modèle YOLOv8n entraîné sur un jeu de données annoté.
- **Robot embarqué** (ZedBoard / ESP32-S3) qui remonte les détections.
- **Alertes en temps réel** : transport des événements IoT, puis Socket.IO et notifications push Firebase (FCM).
- **Application mobile** (React Native / Expo) avec des espaces Agriculteur et Administrateur : inscription et validation des agriculteurs, suivi du robot, détail des alertes, gestion des pesticides.
- **Backend** Node.js (Express, Prisma, Socket.IO) relié à Firebase.

## Modèle d'IA – YOLOv8n

| Paramètre | Valeur |
|---|---|
| Modèle | YOLOv8n (Ultralytics) |
| Tâche | Détection d'objets (classe : `snail`) |
| Images | 640 × 640 |
| Entraînement | 50 époques, batch de 4 |

**Résultats sur le jeu de validation (meilleure époque, n° 40) :**

| Précision | Rappel | mAP@50 | mAP@50-95 |
|---|---|---|---|
| 80,8 % | 83,4 % | **82,7 %** | 57,5 % |

L'objectif fixé (mAP@50 ≥ 80 %) est atteint. Le détail par époque se trouve dans [`model/results.csv`](model/results.csv) et la configuration dans [`model/args.yaml`](model/args.yaml).

📥 **[Télécharger le modèle entraîné (`best.pt`, release v1.0)](https://github.com/yassine2004-siari/Smart-Pest/releases/download/v1.0/best.pt)**

| Courbes d'entraînement | Matrice de confusion | Courbe précision-rappel |
|---|---|---|
| ![](docs/yolo_training_curves.png) | ![](docs/yolo_confusion_matrix.png) | ![](docs/yolo_pr_curve.png) |

### Ré-entraîner le modèle
```bash
pip install ultralytics
yolo detect train model=yolov8n.pt data=data.yaml epochs=50 imgsz=640 batch=4
# ou directement avec le modèle publié :
yolo detect predict model=best.pt source=image.jpg
```

## Architecture
```
Robot (caméra + ESP32-S3 / ZedBoard) ── détection YOLOv8n
        │
        ▼
Backend Node.js (Express, Prisma, Socket.IO) ──► Firebase (Firestore, FCM)
        │
        ▼
Application mobile React Native / Expo (agriculteur, administrateur)
```

| Diagramme de composants | Cas d'utilisation | Séquence « détecter les escargots » |
|---|---|---|
| ![](docs/diagramme_composants.png) | ![](docs/diagramme_cas_utilisation.png) | ![](docs/sequence_detection.png) |

## Structure du dépôt
```
├── App.tsx, src/          # application mobile (composants, services, config Firebase)
├── backend/               # API Node.js : Express, Prisma, Socket.IO, notifications
├── android/               # projet Android (Expo)
├── model/                 # résultats et configuration de l'entraînement YOLOv8n
└── docs/                  # diagrammes et visuels du modèle
```

## Lancer l'application
- `npm install` : installer les dépendances
- `npm start` : lancer Expo
- `npm run android` / `npm run ios` / `npm run web`

Pour le backend, voir [`backend/README.md`](backend/README.md). Copie `backend/.env.example` en `backend/.env` et renseigne tes propres identifiants (ne jamais les publier).

## Auteur
**Yassine Siari**, étudiant en MSc Data Management à l'ECE Paris.
[LinkedIn](https://www.linkedin.com/in/yassine-siari-86066a355) · yassine.siari2004@gmail.com

Travaux présentés dans une publication internationale : *Sustainability* (2026).
