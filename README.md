so this README is for the footage that i have for my game project, so these 2 codes are one that i uploaded the footage in the github cloud, and one for if i do a new video i paste the code so it gets updated:



- this one is the one i used to upload my first set to the cloud (i dont know if i will use it again but just in case):

git init
git lfs install
git lfs track "*.mp4" "*.mov" "*.mkv"
git add .gitattributes
git add .
git commit -m "Back up game footage"
git branch -M main
git remote add origin https://github.com/AchrefMhdoui/Game-Footage.git
git push -u origin main


- this one if i got a new video i right click on the footage folder, Open git Bash here and paste it:

git add VID NAME.MP4
git commit -m "Add new clips"
git push


- if you want to delete a video do this code:

git add -A
git commit -m "Delete video"
git push
