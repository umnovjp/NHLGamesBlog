# NHLGamesBlog
This code allows user to post NHL game reviews online displaying stats that I particularly was intersted in. First a user will select date. ![Alt text](./public/pages/image.png) Then a user selkects game from the list pushing a button. ![Alt text](./public/pages/image-1.png)JavaScript code will display game title, summary of goals and assists and lineups of players for both teams who were on ice when each goal was scored. ![Alt text](./public/pages/image-2.png). User then will enter description of each goal and overall game description in two input fields located one above another.![Alt text](./public/pages/image-3.png)

This script has been developed after another NHL stats page I created earlier: https://github.com/umnovjp/NHLStats. But it is built to post blog online. It has less stats functionality built in. Link above has data for penalties, faceoffs, shots, blocked shots, goals, missed shots. And I could add more data in the future.

There is no live page version. At least for now. If you would like to try it, download from github to local folder, then run it from your laptop. Still this repo has great examples of fs.readfile and fs.writefile. To start program, type node server.js in terminal. Then open http://localhost:3001 in your browser.

Current version was developed to use express.js to create a new blog. Later, I used current files to use databases instead of writing to file. Here is this repo: https://github.com/umnovjp/NHLGamesBlog. I did one react.js NHL project earlier. It kind of worked. Maybe I will make another attempt. 

## Future development
Later I may add more data to reflect which combination of players is on ice when goals are scored, maybe in previous games of the same team as well. But that's for long haul. NHL stats just show plus minus rating for each player. And that one is a little distorted because players do not get minus if goal is scored on PK. In the short term, it would make sense to show that some players were on ice for X goals for and Y goals against, counting those on PK. And check out this repo as well: https://github.com/umnovjp/NHLShiftsStats3. That's my next goal.Also another one: https://github.com/umnovjp/NHLShiftsStats4. And that's what I am proud of. Though job is in progress with algorithms changing frequently.

## Games to run (to be deleted)
incorrect data game WPG SJC 02/24 SJC G is missing during 1st goal 3rd goal is wrong as well because same player is added twice #51. incorrect data stars at cbj on 2/25 on goal 9 same player counted twice. 

incorrect lineup stars goals 5,8,9 on 03/02 53 is counted as D and F. car game on 03/02 1st goal 7 players on ice? There is no #10 in CAR. game cgy at phi 03/04 same goal displayed twice. game 0 3/7 3D home team when 1st goal was scored. game sjc vs col 3/6 goalie is not in lineup goals 1 and 8. game 7 03/06 OT goal displayed twice. game 6 03/06 stars G missing OT goal. game 5 03/06 goalie counted twice goal 6. stl at pit game 03/13 goal recorded twice. vgk sabres game on 3/15 shutout goal recorded 3 times. incorrect lineup col stars game 03/16 last goal #53 shows up as d and as F. cgy vs nyr game 3/18 there is goal #4 which did not happen because of offside. stars tbl game 03/20 incorrect lineup during 4th goal goalie counted twice also incorrect SO goals all to Duchene. Stars game on 03/22 goalie was recorded in ot for away team. WPG WSH game 03/25 3rd goal WPG incorrect lineup #91 is D and F. stars game 4/5 vs PIT. last goal #53 recorded among D and F. lak vs edm game 4/21 no goalie 1st goal lak. stars game 05/01/25 #53 recorded both D and F goals 10 and 11. lak edm game on 05/01/25 96,14 counted as D and F on 6x5. game edm vgk on 5/6 last goal #33 is g and d. game on 5/11 stars goal #1 again #53 is F and D. game stars 5/15 lasat goal #53 is counted as D and F again but #4 is not. I believe Miro played another 5x5 shift in 3rd. 

## Just to review what I am doing (to be deleted)
in server.js file, there are 4 get routes (/, /feedback, /api/tips, /api/feedback) and 2 post routes (/api/feedback, /api/tips). / Forwards to /public/index.html file but /feedback forwards to /public/pages/feedback.html. Two more get routes just read from files. But in 13.2.11 he explained we can use async await in routes, and not in server.js but in userRoutes.js. Turns out there is difference between just catch and try catch. Does not look very useful yet. Turns out async await were there in 13.1.9 and 13.1.10. that's way better over there. I add a review here but I do not add new elements dynamically in lessons 13-14 I can add new elements. This is called ORM. 

## Not related material how to apply exports (to be deleted)
9.15 index.js has `const badmath = require('./badmath.js')`. Full path is included. index.js has function or action: console.log something. badmath.js has one variable and one function that we are exporting using module.exports = {pie, predictable}. Then index.js knows what pie is and what predictable is. Then he reviewed 9.16. index.js to require ('./math.js') but math.js has function then it says module.exports = {function here}. Here is example: module.exports = {sum: (a,b) => a+b}. Then I can use math.sum in index.js. important development 13.2 around 36:50 when he used that to export routes. then another revellation async await. Require may be used only in my side not on server. 

## Temporary notes (to be deleted)
game 0 01/04/26 as test. Three goals look wrong: Period 2 10:14 1814 home #53 playing on D and F, OT 3:40 home #53 playing on D and F, same goal away #93 playing both, period 2 18:39 away #93 playing both. Also when there are multiple SO goals, same player is recorded. There was a game around new year stars against chi when 3 SO goals were scored. Stars Game 01/10 OT goal added twice at different time. Data are not there 01/21/20. 

Reviewing game 7 1/13. 1583 #44 is not displayed instead #13 is displayed as D. Goal recorded as 5x5 though it is a PPG. 1738 PS goal but players recorded on ice. game is no longer there. Typical for games in Canada to delete data after one week. 

Game 3 1/20. Disappeared. Still not visible 1/29. Game 6 1/24 has multiple SO goals. 

Game 0 1/26 last goal displayed twice

game 3 01/26 goalType3 sometimes has 2G (period 2 7:34, period 2 0:55) then goal 33-65,98-17,25 counts goalType3 as 1,2,3,5 (not 6). sometimes 7 players. Game 7 4/10/26 #46 counted twice. Game DAL MIN 4/20/26 both goalies counted twice during goals 1 and 2. PIT DAL game 12/7/25 #28 counted twice on goal #1. DAL WPG game 12/9/25 #10 counted twice durong goal 3. DAL MIN game 4/23/26 last goal counted twice. 

Finally I have solution. I need nested array of players by team, not array of 40 players but 2 arrays of 20 players. 

Contents 
1st second .then 50 data2 schedule
function displayGameData 58
2nd second .then 75 data game info
3rd second .then 93 data3 api/tips

push fulllineup

4th second .then 110 data1 shiftcharts

start 505 if statement 112

final result for fullLineup 225 

end 505 if statement 230 

if data3 contains data loop 239

end if data3 contains data loop 313

end 4rd second .then 333
end 3rd second .then 334
end 2nd second .then 335
end finction displayGameData 336
end 1st second .then 337

for loop fulllineup, if idNumber in fulllineup belongs to idArray. If it does, I need to calculate seasonDataObject. But if it does not I do the same. So I calculate object anyway. And then I want to figure out what to do if I have a player in data3 but he is not in fulllineup. I need to pass object unchanged. from data3 to data3. SO I delete then update element from seasonData if idNumber matched. if did not match it stays the same. and if player is new element is added. Order of actions: create seasonDataObject for current player from fulllineup. Then check if he is in data3. If he is delete update element. If he is not, add. 

idArray calculated line 242
k loop over fulllineup length 244-285
l loop over seasonData length 245-283 

                          for (k=0;k<fullLineup[1].length;k++) { tempIndex=0;
                          for (l=0;l<data3[data3.length-1].seasonData[awayIndex].lineup.length;l++) {if (fullLineup[1][k].playerId===data3[data3.length-1].seasonData[awayIndex].lineup[l].playerId) { tempIndex=1
                            console.log('fullLineup this game', fullLineup[1][k], 'exists already', data3[data3.length-1].seasonData[awayIndex].lineup[l] )

                            fiveOnFiveArray=[], PPArray=[]; PKArray=[]; specialTeamsArray=[]; fiveOnSixArray=[]; sixOnFiveArray=[]; overtimeArray=[];
                            for (m=0;m<2;m++) { // m is goal for or against
                              // seasonDataObject = {playerId: fullLineup[1][k].playerId, teamId: fullLineup[1][k].teamId, fiveOnFive[m]: fullLineup[1][k].fiveOnFive[m] + data3[data3.length-1].seasonData[awayIndex].lineup.fiveOnFive[m]}
                                fiveOnFiveArray.push(fullLineup[1][k].fiveOnFive[m]+data3[data3.length-1].seasonData[awayIndex].lineup[l].fiveOnFive[m]);
                                PPArray.push(fullLineup[1][k].PP[m]+data3[data3.length-1].seasonData[awayIndex].lineup[l].PP[m])
                                PKArray.push(fullLineup[1][k].PK[m]+data3[data3.length-1].seasonData[awayIndex].lineup[l].PK[m])
                                specialTeamsArray.push(fullLineup[1][k].specialTeams[m]+data3[data3.length-1].seasonData[awayIndex].lineup[l].specialTeams[m])
                                fiveOnSixArray.push(fullLineup[1][k].FiveOnSix[m]+data3[data3.length-1].seasonData[awayIndex].lineup[l].FiveOnSix[m])
                                sixOnFiveArray.push(fullLineup[1][k].SixOnFive[m]+data3[data3.length-1].seasonData[awayIndex].lineup[l].SixOnFive[m])
                                overtimeArray.push(fullLineup[1][k].overtime[m]+data3[data3.length-1].seasonData[awayIndex].lineup[l].overtime[m])                                                                
                              }
                            const seasonDataObject = { playerId: fullLineup[1][k].playerId, teamId: fullLineup[1][k].teamId, position: fullLineup[1][k].position, number: fullLineup[1][k].number, fiveOnFive: fiveOnFiveArray, PP: PPArray, 
                              PK: PKArray, specialTeams: specialTeamsArray, fiveOnSix: fiveOnSixArray, SixOnFive: sixOnFiveArray, overtime: overtimeArray, GP: 1 } //GP means games played
                              console.log(seasonDataObject)
                              seasonData[awayIndex].lineup.push(seasonDataObject)


                            // const seasonDataObject = {playerId: fullLineup[1][k].playerId, teamId: fullLineup[1][k].teamId, position: fullLineup[1][k].position, fiveOnFive: , PP: PPArray, 
                            //    PK: PKArray, specialTeams: specialTeamsArray, fiveOnSix: fiveOnSixArray, SixOnFive: sixOnFiveArray, overtime: overtimeArray}
                            // fiveOnFiveArray=[], PPArray=[]; PKArray=[]; specialTeamsArray=[]; fiveOnSixArray=[]; sixOnFiveArray=[]; overtimeArray=[]
                            // GP=data3[data3.length-1].seasonData[awayIndex].lineup[l].GP+1
                            // for (m=0;m<2;m++) {
                            //   // seasonDataObject = {playerId: fullLineup[1][k].playerId, teamId: fullLineup[1][k].teamId, fiveOnFive[m]: fullLineup[1][k].fiveOnFive[m] + data3[data3.length-1].seasonData[awayIndex].lineup.fiveOnFive[m]}
                            //     fiveOnFiveArray.push(fullLineup[1][k].fiveOnFive[m]+data3[data3.length-1].seasonData[awayIndex].lineup[l].fiveOnFive[m]);
                            //     PPArray.push(fullLineup[1][k].PP[m]+data3[data3.length-1].seasonData[awayIndex].lineup[l].PP[m])
                            //     PKArray.push(fullLineup[1][k].PK[m]+data3[data3.length-1].seasonData[awayIndex].lineup[l].PK[m])
                            //     specialTeamsArray.push(fullLineup[1][k].specialTeams[m]+data3[data3.length-1].seasonData[awayIndex].lineup[l].specialTeams[m])
                            //     fiveOnSixArray.push(fullLineup[1][k].FiveOnSix[m]+data3[data3.length-1].seasonData[awayIndex].lineup[l].FiveOnSix[m])
                            //     sixOnFiveArray.push(fullLineup[1][k].SixOnFive[m]+data3[data3.length-1].seasonData[awayIndex].lineup[l].SixOnFive[m])
                            //     overtimeArray.push(fullLineup[1][k].overtime[m]+data3[data3.length-1].seasonData[awayIndex].lineup[l].overtime[m])                                                                
                            //   }
                            // const seasonDataObject = { playerId: fullLineup[1][k].playerId, teamId: fullLineup[1][k].teamId, position: fullLineup[1][k].position, number: fullLineup[1][k].number, fiveOnFive: fiveOnFiveArray, PP: PPArray, 
                            //   PK: PKArray, specialTeams: specialTeamsArray, fiveOnSix: fiveOnSixArray, SixOnFive: sixOnFiveArray, overtime: overtimeArray, GP: 1 } //GP means games played
                            //   seasonData[awayIndex].lineup.push(seasonDataObject);
                            // // fullLineup[x] format: {playerId: X, teamId: Y, position: Z, number: A, fiveOnFive: [B,C], PP: [D,E], PK: [F,G], specialTeams: [H.I], FiveOnSix: [J,K], SixOnFive: [L,M], overtime: [O,p]}
                          }} if (tempIndex===0) { console.log('new player');
                            seasonData[awayIndex].lineup.push(fullLineup[1][k])}
                        } // end k loop for now2