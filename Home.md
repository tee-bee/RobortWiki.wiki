# Creating a Robort JSON Dashboard
***
## Adding your JSON to configuration
In the future, you'll be able to add and work with new dashboards in Robort without touching the code. For now, you'll need to make dashboards selectable by **modifying the configuration drop down directly.**
### Go to Config_tab.html to the section of the code that looks like this (corresponding to the dashboards drop down):
```<div class="form-group">
                                <label for="compOption">What competition season would you like to use?</label>
                                <select id="compOption" class="form-control bg-dark">
                                    <option value="Reefscape">2025 - Reefscape</option>
                                    <option value="Crescendo">2024 - Crescendo</option>
                                    <option value="InfiniteRecharge">2020 - Infinite Recharge (LEGACY)</option>    
                                </select>
                            </div>
```
### Under the latest <option value=...></option> and before</select>, you'll add a configuration option for the dashboard you're creating.
# <option value="competition_name">[year] - Competition</option>
### Replace "competition_name" with the **NAME OF THE DASHBOARD JSON FILE**. If it is not exactly the same, your config option **WILL NOT WORK.**
### Replace "[year]" with the year the competition took place.
### Replace "Competition" with the name of the Competition.