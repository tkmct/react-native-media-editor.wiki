## ios
### image
```js

{
  data: 'data', // data:image/jpeg;base64,' data string required for image
  type: oneOf(['image', 'video']),
  path: string, // asset-path
  firstText: {
    text: string,
    textColor: string, // #ffffff
    backgroundColor: string,
    backgroundOpacity: float,
    fontSize: number,
    left: number,
    top: number,
  },
  secondText: {
    text: string,
    textColor: string, // #ffffff
    backgroundColor: string,
    backgroundOpacity: float,
    fontSize: number,
    left: number,
    top: number,
  },
}

```