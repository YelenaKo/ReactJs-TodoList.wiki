# CSS to SCSS

## Install & rebuild:

```
npm install -g sass
```
   >  _* if you have a problem reloading your app, remove node_modules folder and reinstall it_

```
npm install
```

```
npm rebuild node-sass
```

```
npm install --save node-sass
```
---
## SCSS

## Variables:
```
$primary-color-variable: rgb(34, 53, 107);

.container{
  background: $primary-color-variable;
}
```
## At-Rules:

##  @functions

#### map-get($map, $key)

```
$colors: (
    "primary-background": #fff9d4,
    "primary-blue": #22356b,
    "btn-blue": #121c3a,
);

.container{
  background: map-get( $colors, primary-blue );
}
```
```
$colors: (
    "primary-background": #fff9d4,
    "primary-blue": #22356b,
    "btn-blue": #121c3a,
);

@function color( $color-name ) {
    @return map-get( $colors , $color-name );
}

.container{
   background: color(primary-blue);
}
```
## @mixin and @include
```
@mixin primaryButton {
    cursor: pointer;
    text-align: center;
    background: color(btn-blue);
}

button{
    @include primaryButton;
}
```
```
@mixin primaryButton ($property){
    cursor: pointer;
    text-align: center;
    background: $property;
}
button{
    @include primaryButton(blue);
}
```
```
@mixin switch( $allow: true ){
    @if $allow{
        background: $primery-color;
    }@else{
        background: lighten($primary-color, 30%);
    }
}
.button{
    @include switch( $allow: true )
}
```











