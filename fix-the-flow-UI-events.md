
# Methodisch handelen: Student past aangeboden principes en conventies op het gebied van frontend, interface design en vormgeving toe.


## CSS animation:

```
.rotate {

  animation-name: rotate;
  animation-duration: 2s;

}

@keyframes rotate {
  from {

    transform: rotate(0deg);
  }

  to {

    transform: rotate(360deg);
  }
}
```

## Javascript selector- event- function:

```
//6
//selector
let and = document.querySelector('a:nth-of-type(3)')

//event
and.addEventListener('click', rotatebutton)

//function
function rotatebutton() {
  and.classList.toggle('rotate')
}
```


![IMG_1390](https://user-images.githubusercontent.com/94745953/208309084-d99254b2-5308-45cb-b138-dddefeee7a92.jpg)




Ik heb geprobeerd om UI events, buttons en JavaScript te gebruiken om interactiviteit toe te voegen aan de gebruikersinterface voor deze opdracht. Hiervoor heb ik CSS animations met keyframes gebruikt en voor Javascript heb ik selector, addEventListener, function. 

Ik vind het leuk om te experimenteren met deze verschillende technieken om interactiviteit en visuele effecten toe te voegen aan mijn projecten. Het geeft me de mogelijkheid om mijn creativiteit te tonen en om te proberen interessante en aantrekkelijke gebruikersinterfaces te creëren