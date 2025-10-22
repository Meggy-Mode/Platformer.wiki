## Importing Custom Textures

Once you have made a custom map you can open the Json file that was downloaded and under the texture value add a URL for the image you want to use

```{
  "blocks": [
    {
      "id": 11,
      "type": "grass",
      "width": 2000,
      "height": 2,
      "color": "green",
      "position": { "x": 0, "y": 300 },
      "gravity": true,
      "velocity": 1,
      "texture": "<------Insert Custom Texture Url Here------>",
      "hasTexture": false,
      "solid": true,
      "level": 1
    }
  ]
}```