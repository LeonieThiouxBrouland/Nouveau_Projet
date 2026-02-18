

Final project for the Building AI course
Projet de cours de création d'IA
## Summary

Analyse des expressions faciales pour déterminer l'humeur de l'utilisateur et suggérer une playlist Spotify adaptée. 


## Background

Le principal problème résolu est le manque d'empathie des interfaces numériques. Actuellement, les machines sont "aveugles" à l'état émotionnel de l'utilisateur. Ton IA apporte une solution dans plusieurs domaines :
Accessibilité : Aider les personnes atteintes de troubles du spectre autistique (TSA) à mieux décoder les expressions faciales de leurs interlocuteurs en temps réel.
Expérience Utilisateur (UX) : Permettre aux développeurs de savoir si un utilisateur est frustré, confus ou satisfait sans avoir à lui poser de questions (tests utilisateurs passifs).
Santé Mentale : Suivre l'évolution de l'humeur d'un patient sur le long terme pour détecter des signes de dépression ou d'épuisement professionnel.
Éducation : Un tuteur IA pourrait ralentir ou réexpliquer un concept s'il détecte de la confusion sur le visage de l'étudiant.
Oui, absolument. 
Nous passons en moyenne 6 à 8 heures par jour devant des écrans. Pourtant, la communication humaine est à 93 % non-verbale (ton de la voix, expressions, posture).
Dans le service client, l'incapacité à détecter la colère d'un client mène à une perte de fidélité.
Dans l'enseignement à distance, l'isolement et la déconnexion émotionnelle sont les premières causes d'abandon des cours en ligne (MOOC).

## How is it used?
Le workflow typique se décompose en quatre étapes techniques et interactives :
Capture et Flux : L'utilisateur lance l'application et autorise l'accès à la webcam (ou télécharge une vidéo/image).
Analyse en Temps Réel : * Détection : L'algorithme isole le visage dans l'image.Extraction : Il identifie les points clés (sourcils, bouche, yeux).
Classification : Le modèle $CNN$ (Convolutional Neural Network) calcule les probabilités pour chaque émotion.
Visualisation : Un cadre s'affiche autour du visage avec un label (ex: "Joie - 92%") et potentiellement un emoji ou une barre de score.Action/Feedback : Le système enregistre les données pour un rapport final (ex: "L'utilisateur a été confus pendant 30% de la session") ou déclenche une réponse immédiate.

This is how you create code examples:
```
def main():
   countries = ['Denmark', 'Finland', 'Iceland', 'Norway', 'Sweden']
   pop = [5615000, 5439000, 324000, 5080000, 9609000]   # not actually needed in this exercise...
   fishers = [1891, 2652, 3800, 11611, 1757]

   totPop = sum(pop)
   totFish = sum(fishers)

   # write your solution here

   for i in range(len(countries)):
      print("%s %.2f%%" % (countries[i], 100.0))    # current just prints 100%

main()
```


## Data sources and AI methods
Where does your data come from? Do you collect it yourself or do you use data collected by someone else?
If you need to use links, here's an example:
[Twitter API](https://developer.twitter.com/en/docs)

| Syntax      | Description |
| ----------- | ----------- |
| Header      | Title       |
| Paragraph   | Text        |

## Challenges

What does your project _not_ solve? Which limitations and ethical considerations should be taken into account when deploying a solution like this?

## What next?

How could your project grow and become something even more? What kind of skills, what kind of assistance would you  need to move on? 


## Acknowledgments

* list here the sources of inspiration 
* do not use code, images, data etc. from others without permission
* when you have permission to use other people's materials, always mention the original creator and the open source / Creative Commons licence they've used
  <br>For example: [Sleeping Cat on Her Back by Umberto Salvagnin](https://commons.wikimedia.org/wiki/File:Sleeping_cat_on_her_back.jpg#filelinks) / [CC BY 2.0](https://creativecommons.org/licenses/by/2.0)
* etc
