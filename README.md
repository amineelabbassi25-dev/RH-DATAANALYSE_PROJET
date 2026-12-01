Analyse de l'Attrition des Employés (IBM HR Analytics)

Ce projet présente une analyse exploratoire des données (EDA) portant sur les ressources humaines d'une entreprise, afin d'identifier les principaux facteurs expliquant le départ des employés (**attrition**).


## 🎯 Objectifs du projet
* Évaluer le taux global de départ au sein de l'entreprise.
* Identifier l'impact des variables clés (**département, heures supplémentaires, revenu mensuel, satisfaction au travail**) sur la rétention des talents.
* Formuler des recommandations concrètes pour réduire le turnover

## 📁 Jeu de données
* **Source :** IBM HR Analytics Employee Attrition & Performance (`WA_Fn-UseC_-HR-Employee-Attrition.csv`)
* **Volume :** 1 470 employés (0 valeur manquante, 0 doublon)
* **Variables étudiées :**
  * `Age` : Âge de l'employé
  * `Department` : Département (`Sales`, `Research & Development`, `Human Resources`)
  * `MonthlyIncome` : Revenu mensuel ($)
  * `JobSatisfaction` : Niveau de satisfaction au travail (de 1 = faible à 4 = très élevé)
  * `OverTime` : Heures supplémentaires (`Yes` / `No`)
  * `Attrition` : Départ de l'entreprise (`Yes` / `No`)


## 🔍 Principaux résultats

1. **Taux d'attrition global :** **16,12 %** des employés (237 sur 1 470) ont quitté l'entreprise.
2. **Impact majeur des heures supplémentaires (`OverTime`) :**
   * Employés faisant des heures supplémentaires : **30,53 %** de départs.
   * Employés sans heures supplémentaires : **10,44 %** de départs.
   * *Les employés en surcharge de travail partent près de 3 fois plus que les autres.*
3. **Écart salarial (`MonthlyIncome`) :**
   * Salaire moyen des employés qui restent : **6 832,74 $ / mois**.
   * Salaire moyen des employés qui partent : **4 787,09 $ / mois** (soit environ 30 % de moins).
4. **Satisfaction au travail (`JobSatisfaction`) :**
   * Le taux de départ passe de **22,84 %** pour le niveau de satisfaction 1 (faible) à **11,33 %** pour le niveau 4 (très élevé).
5. **Départements les plus touchés :**
   * **Sales :** ~20,6 % de taux de départ interne (92 départs).
   * **Human Resources :** ~19,0 % de taux de départ interne (12 départs).
   * **Research & Development :** ~13,8 % de taux de départ interne (133 départs).


## 💡 Recommandations RH
* **Réguler les heures supplémentaires :** Rééquilibrer la charge de travail et mieux valoriser les heures supplémentaires pour prévenir l'épuisement professionnel.
* **Revoir la grille salariale :** Réévaluer la rémunération des postes d'entrée et des profils à bas salaires, particulièrement sensibles au turnover.
* **Cibler les départements à risque :** Mettre en place un suivi personnalisé au sein des équipes commerciales (`Sales`) et auprès des collaborateurs exprimant une faible satisfaction.


## 🛠️ Technologies utilisées
* **Langage :** Python 3
* **Bibliothèques :** Pandas, NumPy, Matplotlib, Seaborn
* **Environnement :** Jupyter Notebook


 
