# Windows: sauvegarde en un clic d'un répertoire complet
Ce simple fichier cliquable permet à la fois de sauvegarder le contenu d'un repertoire (par exemple: Documents) et de mettre à jour une sauvegarde déjà présente, à executer librement de temps à autre (execution programmée régulière automatique possible). Si un fichier a été supprimé dans votre répertoire à sauvegarder, ce fichier sera supprimé également dans la sauvegarde, en finalité le contenu de votre sauvegarde sera une copie fidèle du repertoire sauvegardé, nombre de fichiers identique entre la copie et le répertoire original, ainsi que les nomns (en cas de renommage) et le contenu de chaque fichier bien sûr.

Mode d'emploi: Créer un raccourcis de ce .bat, utilisez ensuite ce raccourcis à volonté pour lancer directement la sauvegarde (les fichiers dejà présents dans la sauvegarde sont ignorés s'ils n'ont pas été modifiés depuis la dernière sauvegarde). Ne nécessite pas l'installation d'un logiciel quelconque ou d'un plugin, ce script exécuté en .bat exploite simplement des élémenyts et fonctions déjà présente dans Windows, plus exactement pour cet exemple: robocopy.

--- 
# Windows: quick and easy backup of a folder’s contents
This .bat file lets you back up the contents of a folder (for example, Documents) and update an existing backup. You can run it whenever you like, on a regular basis.

With this version, if a file is deleted from the original folder, running the .bat file will also delete it from the backup. This way, the backup stays an exact copy of the folder being backed up.

Create a shortcut to the .bat file and double-click it to start the backup straight away. No software installation is needed—just a .bat file that uses Robocopy, a feature built into Windows.
