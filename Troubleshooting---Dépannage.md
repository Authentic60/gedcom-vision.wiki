# Troubleshooting / Dépannage
 
**[English](#english) | [Français](#français)**
 
> The macro is in beta. If your problem is not listed, please [open an issue](../issues) with your Excel version and the exact error message. Never attach your GEDCOM file.
 
---
 
## English
 
### The buttons do nothing, or Excel says the macro cannot be found
 
- Make sure the workbook is saved as **`.xlsm`** and that **macros are enabled**.
- If the file was downloaded or received by email, Excel may open it in **Protected View**: click **Enable Editing**, then **Enable Content**.
- Still blocked? Close Excel, right-click the `.xlsm` file in Windows Explorer, choose **Properties**, tick **Unblock** at the bottom of the General tab, and reopen it.
- If the buttons were created in another workbook or the macros are missing, import `AnalyseGedcom.bas` again and rerun `InitialiserClasseur`.
### "Lancez d'abord la macro InitialiserClasseur"
 
The **Accueil** sheet is missing. Run `InitialiserClasseur` (Alt+F8). It creates the sheet and both buttons.
 
### "Impossible de lire ce fichier, ou ce n'est pas un fichier GEDCOM valide"
 
- Check that you picked a `.ged` file and that it opens in a text editor with a header starting with `0 HEAD`.
- Re-export the file from your genealogy software, preferably in **UTF-8**.
- This macro only works on **Excel for Windows**.
### "Fichier introuvable"
 
The file was moved or renamed after loading. Click **Charger le fichier GEDCOM** again.
 
### Accented characters look wrong after importing the `.bas` file
 
Use **File > Import File** in the VBA editor (Alt+F11). Do not copy-paste the file content from a browser, and do not re-save the file as UTF-8 before importing it.
 
### The analysis is slow
 
Large files take longer. Progress is shown in Excel's status bar at the bottom left. Close other heavy workbooks and wait for the final message.
 
### The numbers do not match my genealogy software
 
The macro reads the GEDCOM export, not your software's database. Some programs export fewer details (for example, sources attached in a different way), which changes the counts. Compare with the export, not with the original program.
 
### Compile error or another error message
 
Take a screenshot of the message and the highlighted line in the VBA editor, then open an issue.
 
---
 
## Français
 
### Les boutons ne font rien, ou Excel dit que la macro est introuvable
 
- Vérifiez que le classeur est enregistré en **`.xlsm`** et que les **macros sont activées**.
- Si le fichier a été téléchargé ou reçu par e-mail, Excel peut l'ouvrir en **Mode protégé** : cliquez sur **Activer la modification**, puis **Activer le contenu**.
- Toujours bloqué ? Fermez Excel, faites un clic droit sur le fichier `.xlsm` dans l'Explorateur Windows, choisissez **Propriétés**, cochez **Débloquer** en bas de l'onglet Général, puis rouvrez-le.
- Si les boutons ont été créés dans un autre classeur ou si les macros sont absentes, réimportez `AnalyseGedcom.bas` et relancez `InitialiserClasseur`.
### « Lancez d'abord la macro InitialiserClasseur »
 
La feuille **Accueil** est absente. Lancez `InitialiserClasseur` (Alt+F8) : elle crée la feuille et les deux boutons.
 
### « Impossible de lire ce fichier, ou ce n'est pas un fichier GEDCOM valide »
 
- Vérifiez que vous avez choisi un fichier `.ged` et qu'il s'ouvre dans un éditeur de texte avec un en-tête commençant par `0 HEAD`.
- Réexportez le fichier depuis votre logiciel de généalogie, de préférence en **UTF-8**.
- Cette macro ne fonctionne que sous **Excel pour Windows**.
### « Fichier introuvable »
 
Le fichier a été déplacé ou renommé après le chargement. Cliquez à nouveau sur **Charger le fichier GEDCOM**.
 
### Les accents sont mal affichés après l'import du `.bas`
 
Utilisez **Fichier > Importer un fichier** dans l'éditeur VBA (Alt+F11). Ne copiez-collez pas le contenu depuis un navigateur, et n'enregistrez pas le fichier en UTF-8 avant de l'importer.
 
### L'analyse est lente
 
Les gros fichiers demandent plus de temps. La progression s'affiche dans la barre d'état d'Excel, en bas à gauche. Fermez les autres classeurs lourds et attendez le message final.
 
### Les chiffres ne correspondent pas à mon logiciel de généalogie
 
La macro lit l'export GEDCOM, pas la base de votre logiciel. Certains programmes exportent moins de détails (par exemple des sources rattachées autrement), ce qui change les comptes. Comparez avec l'export, pas avec le programme d'origine.
 
### Erreur de compilation ou autre message d'erreur
 
Faites une capture d'écran du message et de la ligne surlignée dans l'éditeur VBA, puis ouvrez une issue.