# 📱 LAB 4 — Manipulation Dynamique des Fragments

## 🎯 Objectif

Ce TP a pour objectif de comprendre et manipuler les fragments dynamiques en Android en utilisant :

* `FragmentManager`
* `FragmentTransaction`

L'application permet de naviguer entre deux fragments à l’aide de boutons et de gérer la pile de navigation (Back Stack).

---

## 🧱 Structure du projet

Le projet contient :

* **MainActivity** → activité principale
* **FragmentOne** → premier fragment (interaction avec bouton)
* **FragmentTwo** → deuxième fragment (SeekBar dynamique)

---

## 🖥️ Interface utilisateur

L’interface principale est composée de :

* 🔘 Deux boutons :

  * *Fragment 1*
  * *Fragment 2*
* 📦 Un conteneur (`FrameLayout`) pour afficher les fragments

---

## ⚙️ Fonctionnement

### 🔹 Navigation entre fragments

La navigation est gérée par la méthode :

```java
replaceFragment(Fragment fragment, boolean addToBackStack)
```

Elle permet de :

* remplacer le fragment affiché (`replace()`)
* ajouter la transaction à l’historique (`addToBackStack()`)
* valider la transaction (`commit()`)

---

### 🔹 FragmentOne

* Affiche un texte
* Contient un bouton "Dire bonjour"
* Met à jour le texte dynamiquement

👉 Interaction :

```java
btnHello.setOnClickListener(v -> 
    tv.setText("Bonjour depuis Fragment 1 !")
);
```

---

### 🔹 FragmentTwo

* Contient une `SeekBar`
* Affiche une valeur dynamique
* Sauvegarde l’état lors de la rotation

👉 Sauvegarde de l’état :

```java
outState.putInt(KEY_PROGRESS, progress);
```

---

## 🔄 Gestion du Back Stack

Grâce à :

```java
ft.addToBackStack(null);
```

L'utilisateur peut :

* naviguer entre fragments
* revenir en arrière avec le bouton **Back**

---

## 📸 Captures d’écran

### 🔹 Fragment 1 (état initial)

![WhatsApp Image 2026-03-22 at 12 54 05 AM](https://github.com/user-attachments/assets/7c9d4b0e-aa75-4c97-93c4-ce5f85ea4d53)


---

### 🔹 Fragment 1 après interaction

![WhatsApp Image 2026-03-22 at 12 54 22 AM](https://github.com/user-attachments/assets/22a00301-d668-4485-a7de-81d1d88a6206)


---

## 🎨 Améliorations UI

* Ajout de `padding` pour améliorer l’affichage
* Meilleure gestion de l’espace avec `layout_weight`
* Interface plus lisible et équilibrée

---

## 🧠 Conclusion

Ce TP nous a permis de :

* Comprendre le fonctionnement des fragments dynamiques
* Manipuler `FragmentManager` et `FragmentTransaction`
* Gérer la navigation avec le Back Stack
* Créer une interface interactive et adaptable

---

## 🚀 Bonus (optionnel)

* Ajout d’animations entre fragments
* Communication entre fragments et activité
* Utilisation de Navigation Component

---

## 👨‍💻 Auteur

* Nom : *SOUKAINA IMAGHRI*
* Projet : LAB 4 Android — Fragments Dynamiques
