# Getting Started
A few packages and libraries need to be installed to get this project up and running
## Node.js, npm and npx
[Get it here](https://nodejs.org/en/download/)
## React
[Check it out here!](https://reactjs.org/docs/getting-started.html)
## Metamask
Download the chrome extension to create and manage your crypto wallet [here](https://chrome.google.com/webstore/detail/metamask/nkbihfbeogaeaoehlefnkodbefgpgknn?hl=en)

## Get the project running
1. **Clone the repository ** 
    `git clone https://github.com/jweiss0/OSS-CryptoCasino.git`
2. **Open a command prompt**  
    navigate to your newly downloaded repository and use `cd`
3. **Get the backend running  **
    Make sure you are at the root of the project  
    `npm install`
4. **Run the following commands**  
```
npx hardhat accounts
npx hardhat compile
npx hardhat clean
npx hardhat test
npx hardhat node
npx hardhat help
REPORT_GAS=true npx hardhat test
npx hardhat coverage
npx hardhat run scripts/deploy.ts
TS_NODE_FILES=true npx ts-node scripts/deploy.ts
npx eslint '**/*.{js,ts}'
npx eslint '**/*.{js,ts}' --fix
npx prettier '**/*.{json,sol,md}' --check
npx prettier '**/*.{json,sol,md}' --wr
npx solhint 'contracts/**/*.sol'
npx solhint 'contracts/**/*.sol' --fix
```
5. **Run the React Web App**  
    Navigate to the /frontend folder  
    `npm install`  
    `npm start`   

## Everything should be running!
You can now begin development

