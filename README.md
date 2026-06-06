# 🛸 Radar ElleStime — ISS Tracker

> Créé pour la Journée des Femmes dans la Science | *Built for Women in Science Day*  
> Événement [ElleStime](https://elllestime.fr) — présenté à des élèves de 5ème et 4ème

---

## 🇫🇷 Français

### C'est quoi ?

**Radar ElleStime** est une application web interactive qui affiche en temps réel la position de la Station Spatiale Internationale (ISS) sur un globe 3D, accompagnée d'un quiz géographique sur les pays survolés.

Ce projet a été codé en moins d'une semaine pour une présentation lors d'un événement **ElleStime**, dont l'objectif est de promouvoir les sciences et le numérique auprès des jeunes filles. Il a été présenté à des élèves de collège (5ème et 4ème) pour leur montrer concrètement ce qu'on peut créer avec du code.

### Fonctionnalités

- 🌍 Globe 3D interactif (Three.js)
- 🛸 Position de l'ISS mise à jour en temps réel
- 🧭 Quiz géographique : devine le pays que l'ISS survole en ce moment
- 🚀 Drapeaux et noms des pays via API

### Technologies

| Technologie | Usage |
|---|---|
| Three.js | Globe 3D et rendu spatial |
| API Open Notify | Position temps réel de l'ISS |
| REST Countries API | Données géographiques et drapeaux |
| HTML / CSS / JavaScript | Interface et logique |

### APIs utilisées

- Position ISS : `http://api.open-notify.org/iss-now.json`
- Pays du monde : `https://restcountries.com/v3.1/all?fields=name,latlng,flags,translations`

### Démo en direct

👉 [https://deotyma.github.io/ISS/](https://deotyma.github.io/ISS/)

---

## 🇬🇧 English

### What is it?

**Radar ElleStime** is an interactive web app that displays the real-time position of the International Space Station (ISS) on a 3D globe, paired with a geographic quiz about the countries being flown over.

This project was built in under a week for a presentation at an **ElleStime** event — an initiative promoting science and technology among young girls. It was demonstrated live to middle school students (ages 12–14) to show them what you can build with code.

### Features

- 🌍 Interactive 3D globe (Three.js)
- 🛸 Real-time ISS position tracking
- 🧭 Geographic quiz: guess which country the ISS is flying over right now
- 🚀 Country flags and names via API

### Tech Stack

| Technology | Usage |
|---|---|
| Three.js | 3D globe and space rendering |
| Open Notify API | Real-time ISS position |
| REST Countries API | Geographic data and flags |
| HTML / CSS / JavaScript | UI and logic |

### APIs Used

- ISS position: `http://api.open-notify.org/iss-now.json`
- World countries: `https://restcountries.com/v3.1/all?fields=name,latlng,flags,translations`

### Live Demo

👉 [https://deotyma.github.io/ISS/](https://deotyma.github.io/ISS/)

---

*Projet réalisé avec ❤️ pour donner envie aux filles de coder.*  
*Built with ❤️ to inspire girls to code.*
