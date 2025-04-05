<img width="707" alt="Screenshot 2025-04-05 at 17 25 46" src="https://github.com/user-attachments/assets/7f4a51d9-9d2b-4b46-b862-3201b1143339" />
<img width="725" alt="Screenshot 2025-04-05 at 17 26 59" src="https://github.com/user-attachments/assets/1c937f29-4ce8-4a7c-b81b-02810e0441f9" />
<img width="715" alt="Screenshot 2025-04-05 at 17 27 16" src="https://github.com/user-attachments/assets/5c69bc34-d7f1-4d38-8f52-a94bbc47492f" />

```
        if (this.playerNumber === 0) {
          drawingContext.shadowBlur = 60; // Increased blur
          drawingContext.shadowColor = 'rgba(40, 233, 255, 615)'; // Blue
          tint(40, 233, 255, 140); // blue
          // Green cloaked
        } else if (this.playerNumber === 1) {
          drawingContext.shadowBlur = 60; // Increased blur
          drawingContext.shadowColor = 'rgba(38, 255, 168, 615)'; // Green
          tint(38, 255, 168, 140); // green
          // Blue normal
        } else if (this.playerNumber === 2) {
          drawingContext.shadowBlur = 60; // Increased blur
          drawingContext.shadowColor = 'rgba(40, 233, 255, 615)'; // Blue
          // Green normal
        } else if (this.playerNumber === 3) {
          drawingContext.shadowBlur = 60; // Increased blur
          drawingContext.shadowColor = 'rgba(38, 255, 168, 615)'; // Green
        }
        image(flightImages[this.playerNumber], 0, 0, this.diameter * 1.5, this.diameter * 1.5);
```

Try it our here (the first two client logging in will have cloaked spacecrafts):
https://spacemanjens.github.io/spaceStrategoGameAreaMinimalSpacecraftAndShootingPOC/index.html?v=1
