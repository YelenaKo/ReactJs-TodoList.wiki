# CSS to SCSS

* [Install & rebuild](#install--rebuild)
* [SCSS variables](#variables) 
* [At-Rules](#at-rules)
    * [@functions](#functions)
        * [map-get](#map-getmap-key)
    * [@mixin and @include](#mixin-and-include)
    * [@content](#content)
    * [@extend](#extend)
---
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
@mixin switch( $container-width, $container-color){
    @if $container-width >= 768px {
        background: $container-color;
    }@else{
        background: lighten($container-color, 30%);
    }
}

.container{
    @include switch( 800px, $primary-color )
}
```
## @content
```
$mobile: 768px;

@mixin mobile {
    @media(max-width: $mobile){
        @content;
    }
}

body {
    margin: 0; 
    @include mobile{ 
      background-color: color(primary-blue);
    }
}
```
```
@mixin media-md {
    @media screen and(min-width: 768px){
        @content;
    }
}

@include media-md{
    .container{
        background-color: color(primary-blue);
    }
}
```

## @extend 
```
<div class="content1 content2" />

.content2 {
     @extend .content1;
}
```
```
<div class="content1" />
<div class="content2" />     

.content2 {
     @extend .content1;
}
```









