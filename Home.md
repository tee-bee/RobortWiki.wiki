# Creating a Robort JSON Dashboard
### Adding your JSON to configuration
In the future, you'll be able to add and work with new dashboards in Robort without touching the code. For now, you'll need to make dashboards selectable by **modifying the configuration drop down directly.**
Go to Config_tab.html to the section of the code that looks like this (corresponding to the dashboards drop down):
```
<div class="form-group">
                                <label for="compOption">What compzetition season would you like to use?</label>
                                <select id="compOption" class="form-control bg-dark">
                                    <option value="Reefscape">2025 - Reefscape</option>
                                    <option value="Crescendo">2024 - Crescendo</option>
                                    <option value="InfiniteRecharge">2020 - Infinite Recharge (LEGACY)</option>    
                                </select>
                            </div>
```
Under the latest <option value=...></option> and before</select>, you'll add a configuration option for the dashboard you're creating.<br>
```
<option value="competition_name">[year] - Competition</option>
```

Replace "competition_name" with the <b>NAME OF THE DASHBOARD JSON FILE</b>. If it is not exactly the same, your config option **WILL NOT WORK.**
Replace "[year]" with the year the competition took place.
Replace "Competition" with the name of the Competition.
***
### Creating your dashboard file
Make a new JSON file in the dashboard directory (it has Crescendo.json, Reefscape.json, etc). It should be titled [what you replaced "competition_name" with earlier].json `For example, if I replaced "competition_name" with beep, my file should be called beep.json.`
(From here on out, I'll be working under the assumption that my competition name is "beep".)

Copy [this entire block of code](https://github.com/tee-bee/RobortWiki/wiki/Robort-JSON-Template) into your file. We'll walk through what to do to make changes step by step next.

#### "fieldImage": "images/.png",
**This line controls the background image you see on the field dashboard.** In order for this to display properly, you should upload a 
**__1536x664px** size image of the field to the images directory. This should be as clean as possible and can usually be found via the game manual, Chief Delphi, etc. [Example here.](https://github.com/Skac121245/Robort/blob/robortOfficialPlusScouting/images/reefscapefield.png?raw=true). You might need to do some resizing or tweaking as well. This should be uploaded under naming convention "[competition]field.png"
