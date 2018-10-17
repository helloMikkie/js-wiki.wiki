# mouse position

## html
```html
<body>
  <div class="container"></div>
</body>
```

## css

``` css
.container{
  position: absolute;
  top:0;
  left:0;
}
.red {
  width: 20px;
  height: 20px;
 }
```
## js
```javascript

const container = document.querySelector('.container')

const addStamp = function(x,y){
  // console.log(x,y)

  const div = document.createElement('div')
  div.setAttribute('class',"red")
  // console.log(div)
  div.style.left = `${x}px`
  div.style.top = `${y}px`
  container.appendChild(div)

}

document.addEventListener('click', function(event){
  // console.log(event)
  addStamp(event.pageX, event.pageY)
})
```
