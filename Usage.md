# Usage
 
**[English](#english) | [Français](#français)**
 
---
 
## English
 
### Run an analysis
 
1. Open your `.xlsm` workbook and enable macros.
2. On the **Accueil** sheet, click **Charger le fichier GEDCOM** (load the GEDCOM file) and pick your `.ged` file.
   - The path appears next to *Fichier chargé*, and the status says the file is loaded.
3. Click **Lancer l'analyse** (run the analysis).
   - Progress is shown in Excel's status bar. Large files may take a little while.
4. Two sheets are created:
   - `ToDo yymmdd-hhmm`: the to-do list
   - `Fiches yymmdd-hhmm`: people with incomplete records, ranked by priority
5. A summary message tells you how many people, families and tasks were found.
### Work through the to-do list
 
- Change the **Statut** (status) column using the dropdown: *À faire* (to do), *En cours* (in progress), *Bloqué* (blocked), *Terminé* (done).
- Done tasks are greyed out and struck through, and the progress cell updates.
- A due date shown in red means it has passed and the task is not done.
- Use the **Notes** column and the filters in the header row as you like.
- The **Fiches concernées** column gives the number of records affected by each task.
### Analyse another GEDCOM file
 
Click **Charger le fichier GEDCOM** again, pick the new file and click **Lancer l'analyse**. A new pair of sheets is created. Previous sheets are kept, and the **Accueil** sheet keeps a history with clickable links.
 
### Tips
 
- The figures are frozen at analysis time. After fixing your tree, export a new GEDCOM and run a new analysis to measure your progress.
- Do not publish your GEDCOM file anywhere: it contains information about real people, including living ones.
---
 
## Français
 
### Lancer une analyse
 
1. Ouvrez votre classeur `.xlsm` et activez les macros.
2. Sur la feuille **Accueil**, cliquez sur **Charger le fichier GEDCOM** et choisissez votre fichier `.ged`.
   - Le chemin s'affiche à côté de *Fichier chargé*, et le statut indique que le fichier est chargé.
3. Cliquez sur **Lancer l'analyse**.
   - La progression s'affiche dans la barre d'état d'Excel. Les gros fichiers peuvent demander un peu de temps.
4. Deux feuilles sont créées :
   - `ToDo aammjj-hhmm` : la to-do list
   - `Fiches aammjj-hhmm` : les personnes aux fiches incomplètes, classées par priorité
5. Un message récapitulatif indique le nombre de personnes, de familles et de tâches trouvées.
### Avancer dans la to-do list
 
- Modifiez la colonne **Statut** avec la liste déroulante : *À faire*, *En cours*, *Bloqué*, *Terminé*.
- Les tâches terminées sont grisées et barrées, et la case d'avancement se met à jour.
- Une échéance en rouge est dépassée et la tâche n'est pas terminée.
- Utilisez la colonne **Notes** et les filtres de la ligne d'en-tête comme vous voulez.
- La colonne **Fiches concernées** donne le nombre de fiches touchées par chaque tâche.
### Analyser un autre fichier GEDCOM
 
Cliquez à nouveau sur **Charger le fichier GEDCOM**, choisissez le nouveau fichier et cliquez sur **Lancer l'analyse**. Une nouvelle paire de feuilles est créée. Les précédentes sont conservées, et la feuille **Accueil** garde un historique avec liens cliquables.
 
### Conseils
 
- Les chiffres sont figés au moment de l'analyse. Après avoir corrigé votre arbre, exportez un nouveau GEDCOM et relancez une analyse pour mesurer vos progrès.
- Ne publiez votre fichier GEDCOM nulle part : il contient des informations sur des personnes réelles, dont des personnes vivantes.