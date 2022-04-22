Welcome to the ed.test wiki!

Cypress: to run, install cypress following below information. When you've installed cypress, cd into the folders where the code is and run
./node_modules/.bin/cypress open, then click on the required file on the cypress runner.

On my code, paste the code into your editor, name it ed.js for instance and follow the flow below to install cypress framework

Set up - create a folder on your desktop
1.	Install node js go to nodejs/download and select for your OS.
	- confirm on terminal that node js has been installed “ node -v ”
2.	Install git, download for your OS, 
	- confirm on terminal that git has been installed “ git —version ”
3.	Editor - I use VS code
4.	Create an empty folder on your desktop or repo, then open VS code - idea is to create package.json file, to handle packages
5.	Run npm init - provide description for the company you’re working for “ xyz corporation “
7.	Run “ npm install --save-dev cypress@8.3.1 “, where 8.3.1 is the version required.
8.	To open cypress for the first time, type the following: ./node_modules/.bin/cypress open
- You will notice that on the integration folder on VS code, it has all the default examples cypress provides us
8.1.	You may add “Ranorex Selocity” to chrome browser to help as selector locator….
9.	To update cypress type, “ npm install --save-dev cypress @8.3.1 “
10.	Mocha.js (mochas.org) comes bundles with 2 function calls - 
	- describe - groups of test cases
	- it - actual action performed 
describe(“something”, () => {
	it(“should have something”, () => {
 });
});

11.	Cypress has a way of getting element for us, also good to look at dev tools to refine our test cases - from being flakey

12. To trigger one sets of test caresses, use mocha where it(“”,() =>{});
-	type it as follows   it.only(“”,() =>{});

13.	to turn off errors unwanted:     Cypress.on('uncaught:exception', (err, runnable) => {return false})
	- alternatively, type “ cypress.server.default  “ into the index.js file, from the support folder, open, to manage the XHR files

			Cypress.Server.defaults({
    				whitelist: (xhr) => {
        			return true;
    					}
						})

14. Chai is an assertion library which helps with cypress assertions


