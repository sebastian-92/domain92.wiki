> [!warning] 
> 🚧🏗️This wiki is under construction. There may be incorrect or incomplete information.🏗️🚧
## Note: This method no longer works (at least with versions < 1.3.2) (1.3.2 might fix this but it lowk needs to be tested) , Replit now blocks temp mail services (at least guerillamail) :(
Using Replit is very simple, which is why I like it. [Sign up for Replit here!](https://replit.com) 

Once you have signed up, click 
![image](https://github.com/user-attachments/assets/c6288945-29cc-4a0d-9d27-08345b723f4a).

Press `Choose a Template` 
![image](https://github.com/user-attachments/assets/f554135d-aa02-4a95-981c-8e716679cf80)

Choose `Python` as your template. 
![image](https://github.com/user-attachments/assets/1285a885-253b-496b-aa0a-37c0ac2ef2ff)

Name your project and click `Create App`.

## Changing Python Version

Once you are in your app, the python version will be incompatible with Domain92, so we need to change it.
To do this, click the ![image](https://github.com/user-attachments/assets/c9369e4c-0cde-4e1d-92b6-103e034a49e9) `Open Files` button.


Then, click the three dots and select `Show Hidden Files` 
![image](https://github.com/user-attachments/assets/72c077c1-4879-4345-8cd6-7dc9bae0aa86)

This will show the `.replit` file, which is the config for the project. 
![image](https://github.com/user-attachments/assets/a9be2407-1991-4be7-9773-808222e60528)

Open this file and change `modules = ["python-3.11"]` to `modules = ["python-3.12"]`.
![image](https://github.com/user-attachments/assets/8e911587-07c3-47f2-983b-f2caf5193b42)

Once you have done this, hit `Ctrl+S`. Congrats! You're halfway there.

## Installing Domain92

In Replit, click the plus sign to open a new "tab"
![image](https://github.com/user-attachments/assets/5d979820-59e5-4561-ae56-ba6359706cc9)

Search for the Shell and click on it.
![image](https://github.com/user-attachments/assets/5b94650e-e9f3-4eb5-b83b-dcd646c3e2d6)

Type 
```bash 
pip install domain92 socks5
```
**This next step is optional, but required if you want auto solve captcha in versions <1.1.0:** 

**UPDATE!:** Tesseract will be included automatically from version 1.1.0 and up!

Then, type
```bash
tesseract
```
and select the one that is named `tesseract` with no numbers:
![image](https://github.com/user-attachments/assets/4d6e27b7-53ed-461a-972a-72e26ec99acf)


## You're done! 
Check out [Usage](https://github.com/sebastian-92/domain92/wiki/Usage#usage) for instructions on how to use the tool. 