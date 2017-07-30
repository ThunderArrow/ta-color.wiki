# Introduction
TA-Color is a npm module developed in typescript which make color manipulation easier. It allows you to make common operation on colors and create colors from RGB, HSL, HexCode or named web color.

# Create a Color object
To create a color object you have multiple static methods.

## RGB components
You can create a Color object from its RGB components.

`const color = Color.fromRGBA(red, green, blue, alpha);`
Red, green and blue parameters must be number between 0 and 255. Alpha is an optional float between 0 and 1.

## HSL components
You can create a Color object from its HSL components.

`const color = Color.fromHSLA(hue, saturation, lightness, alpha);`

Hue is a number between 0 and 359. Saturation and lightness are both percentages. Like for RGB, the alpha parameters is an optional float between 0 and 1.

## HSV components
you can create a Color object from its HSV components. The parameters are the same as the fromHSLA method.

`const color = Color.fromHSVA(hue, saturation, brightness, alpha);`

## Names
The Color object provides static getters for each named colors declared in CSS. You can find the full list of the named colors [https://www.w3schools.com/cssref/css_colors.asp](here).

## Strings
You can parse a string to a Color object. The accepted formats are:
* rgb(xxx, yyy, zzz) and rgba(xxx, yyy, zzz, alpha), using the fromRGBAString method
* hsl(xxx, yyy%, zzz%) and hsla(xxx, yyy%, zzz%, alpha), using the fromHSLAString method
* #aabbccdd hex code, using the fromHexCode method

If you don't know the format of the string, you can use the fromString method which accepts rgb strings, hsl string, hex codes and names.

# Getters
A Color object provides several getter to access its components.
* red, green, blue for RGB values
* hue, saturation and lightness for HSL values
* brightness and brightnessSaturation for HSV values
* alpha to get the opacity
* hexCode to get the hex code string
* rgb, rgba, hsl, hsla to get the css strings
* luminance
* luma to get to luminance of the gamma corrected color

# Operations
The Color object provides several method to make common operations on the color:
* `color.inverse()`
* `color.grayscale()`
* `desaturate(percent: number)`
* `saturate(percent: number)`
* `darken(percent: number)`
* `lighten(percent: number)`
* `spin(degrees: number)`
* `tint(weight: number)`
* `shade(weight: number)`
* `contrast([dark: Color], [light: Color])`
* `mix(other: Color, weight: number)`
* `multiply(other: Color)`
* `screen(other: Color)`
* `overlay(other: Color)`
* `hardlight(other: Color)`
* `difference(other: Color)`
* `average(other: Color)`
* `negation(other: Color)`
* `gammaCorrection([gamma: number])