# Have Weird Pink Objects From Assets in the Scene View? No Worries! This is an Easy Fix (Most Likely)

### Steps 1 (and 2 I guess): Check the Main Folder of the Asset in the Project Viewer. Then proceed to the main source folder of that Asset.
<img width="970" height="562" alt="Screenshot 2026-10-09 232135" src="https://github.com/user-attachments/assets/b6fdfd5c-0f9f-4359-8a29-54285c251aa1" />

### Step 3: Ensure that the imported asset objects support the URP pipeline (for shader purposes; this is what is set as the default in our projoect)

<img width="967" height="563" alt="Screenshot 2026-10-09 232151" src="https://github.com/user-attachments/assets/131c0a37-7797-4ab3-afb7-bfc824b2faeb" />


This good. Laptop no blow up

<img width="969" height="565" alt="Screenshot 2026-10-09 232201" src="https://github.com/user-attachments/assets/6dfa47bd-fd0b-4954-8dbb-2c4fb1bd6500" />


This very bad. Laptop go blow up (HDURP is NOT supported with our project and depending on your laptop, it won't even run 💔).

### Last Step: Import URP compatible assets in that same panel if you haven't already

### Once you verify that the assets imported are indeed URP compatible, your assets should automatically render properly into the scene view. If it doesn't or you only have a non-compatible asset collection, please delete and find a new compatible asset similar to the original asset that is URP compatible.

### As always, ensure you update all changes to the team Git Repo. 

## Have questions? Contact the team Discord for help!






