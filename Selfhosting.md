## Selfhosting
To selfhost Prodigy, follow these instructions.

**Prerequisites:**
- [Node.js](https://nodejs.org/) 15+
- [npm](https://www.npmjs.com/) (usually packaged with Node)
- [Git](https://git-scm.com/)
  
**Step 1:**  
Clone this repository to your local computer.  
```  
git clone https://github.com/thaddeuskkr/Prodigy
cd Prodigy
```  
  
**Step 2:**
After navigating to the root directory of the bot, install all required packages.  
```  
npm install
```  

**Step 3:**
After installing all packages, fill out the configuration.  
Windows: `Fill out the configuration and rename config-example.json to config.json`  
MacOS / Linux:  
```  
mv config-example.json config.json  
nano config.json   
```  
  
**Step 4:**
Assuming you've filled out the configuration file correctly, run the bot and you're good to go!  
```
npm start
```