# Ex09 Event Registration Web Application
## Date:20.12.26

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
```
index.html
<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone-pro-max" ><img class="images" src="img/images-1-1.png" />
<div class="batmiton-tournament" >batmiton<br/>tournament</div></div>
</body>
</html>

globals.css
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Kablammo-Eek", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Kablammo-Eek";
  src: local("Kablammo-Eek");
}

style.css
.iphone-pro-max {
  background-color: #ffffff;
  width: 100%;
  min-width: 440px;
  min-height: 956px;
  position: relative;
}

.iphone-pro-max .images {
  position: absolute;
  top: 0;
  left: 0;
  width: 440px;
  height: 956px;
  aspect-ratio: 0.63;
  object-fit: cover;
}

.iphone-pro-max .batmiton-tournament {
  position: absolute;
  top: 732px;
  left: 17px;
  font-family: "Kablammo-Eek", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 48px;
  letter-spacing: 0;
  line-height: normal;
}
```

## OUTPUT:
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/d8261aa9-ee5e-40c5-a08d-48d47743ee22" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/88384b37-3742-4048-a3ae-63dc74bb6c60" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/72237e09-20fa-4efc-bd35-428bfef31bce" />




## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
