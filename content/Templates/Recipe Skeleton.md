---
images: 
---
![[|500]]

<%* 
// Function to convert minutes back to readable format
function minutesToTime(minutes) {
    if (minutes === 0) return "0min";
    
    const hours = Math.floor(minutes / 60);
    const mins = minutes % 60;
    
    if (hours > 0 && mins > 0) {
        return `${hours}hr ${mins}min`;
    } else if (hours > 0) {
        return `${hours}hr`;
    } else {
        return `${mins}min`;
    }
}

const dishName = await tp.system.prompt("Dish Name");

// Prep Time - Hours and Minutes
const prepHours = await tp.system.suggester(
    ["0", "1", "2", "3", "4", "5", "6", "7", "8", "9", "10"], 
    [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10],
    false,
    "Prep Time - Hours"
);
const prepMins = await tp.system.suggester(
    ["0", "5", "10", "15", "20", "25", "30", "35", "40", "45", "50", "55"], 
    [0, 5, 10, 15, 20, 25, 30, 35, 40, 45, 50, 55],
    false,
    "Prep Time - Minutes"
);
const prepMinutes = (prepHours * 60) + prepMins;
const prepTime = minutesToTime(prepMinutes);

// Cook Time - Hours and Minutes
const cookHours = await tp.system.suggester(
    ["0", "1", "2", "3", "4", "5", "6", "7", "8", "9", "10"], 
    [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10],
    false,
    "Cooking Time - Hours"
);
const cookMins = await tp.system.suggester(
    ["0", "5", "10", "15", "20", "25", "30", "35", "40", "45", "50", "55"], 
    [0, 5, 10, 15, 20, 25, 30, 35, 40, 45, 50, 55],
    false,
    "Cooking Time - Minutes"
);
const cookMinutes = (cookHours * 60) + cookMins;
const cookTime = minutesToTime(cookMinutes);

// Calculate total time
const totalMinutes = prepMinutes + cookMinutes;
const totalTime = minutesToTime(totalMinutes);

const servings = await tp.system.prompt("Servings (e.g., 21)");

const cuisine = await tp.system.suggester(["french", "italian", "chinese", "japanese", "mexican", "indian", "thai", "american", "mediterranean", "korean", "vietnamese", "greek", "spanish", "middle eastern", "caribbean", "german", "british", "moroccan", "brazilian", "turkish", "lebanese", "ethiopian", "peruvian", "cajun", "creole", "scandinavian", "russian", "polish", "portuguese", "argentinian", "cuban", "malaysian", "indonesian", "filipino", "soul food", "southern", "tex-mex", "fusion"], ["french", "italian", "chinese", "japanese", "mexican", "indian", "thai", "american", "mediterranean", "korean", "vietnamese", "greek", "spanish", "middleeastern", "caribbean", "german", "british", "moroccan", "brazilian", "turkish", "lebanese", "ethiopian", "peruvian", "cajun", "creole", "scandinavian", "russian", "polish", "portuguese", "argentinian", "cuban", "malaysian", "indonesian", "filipino", "soulfood", "southern", "texmex", "fusion"]);
const course = await tp.system.suggester(["Main Course", "Appetizers", "Beverages", "Breakfast", "Dessert", "Sauces", "Sides", "Soups & Salads"], ["mains", "appetizers", "beverages", "breakfast", "dessert", "sauces", "sides", "soupsandsalads"]);

// Rename the file to the dish name
await tp.file.rename(dishName);
%>
| Prep Time | Cooking Time | Total Time | Servings |
| --------- | ------------ | ---------- | -------- |
| <% prepTime %> | <% cookTime %> | <% totalTime %> | <% servings %> |
Cuisine: #<% cuisine %>
Course: #<% course %>
### Ingredients

### Instructions