# SpotManager – Gestion de réservation de locaux  
Application WPF (.NET 8) permettant aux étudiants et au personnel du cégep de **rechercher, réserver et gérer** des postes de travail ou des locaux.

---

## 1. Aperçu visuel

| Connexion | Calendrier | Faire une réservation | Réservation de local | Vos réservations |
|-----------|------------|-----------------------|----------------------|------------------|
| ![login](https://github.com/DiegoFanara/projet-FRDM/blob/devDiego2/imgs/image_login.jpg) | ![calendrier](https://github.com/DiegoFanara/projet-FRDM/blob/devDiego2/imgs/image_calendrier.jpg) | ![reservation](https://github.com/DiegoFanara/projet-FRDM/blob/devDiego2/imgs/image_faire_reservation.jpg) | ![resevationLocal](https://github.com/DiegoFanara/projet-FRDM/blob/devDiego2/imgs/image_reserver_local.jpg) | ![vosReservation](https://github.com/DiegoFanara/projet-FRDM/blob/devDiego2/imgs/image_vos_reservation.jpg) |

---

## 2. Prérequis

| Outil | Version minimale | Pourquoi |
|-------|------------------|----------|
| **Windows 10/11 64 bits** | – | WPF nécessite Windows |
| **.NET SDK 8.0 (8.0.2xx)** | 8.0.201 ou + | Compilation/runtime |
| **Visual Studio 2022** | 17.10 ou + | Charge la solution (*.sln*)<br>✔️ Workload « .NET Desktop Development » |
| **Git** | 2.x | Cloner le dépôt |

> **Option CLI**  
> Les étapes 3 et 4 peuvent être effectuées uniquement avec `dotnet` si vous préférez ne pas utiliser Visual Studio.

---

## 3. Installation rapide

```bash
# 1. Clone du dépôt
git clone https://github.com/DiegoFanara/projet-FRDM.git
cd projet-FRDM

# 2. Ouvrir la solution
#    a) Via l’IDE : double-cliquez sur SpotManager/SpotManager.sln
#    b) Ou via CLI :
dotnet restore SpotManager/SpotManager.sln
dotnet build   SpotManager/SpotManager.sln
