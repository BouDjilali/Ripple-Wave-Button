🌊 RippleWave Button

An interactive button component that creates a beautiful ripple animation effect from wherever your mouse touches it.

📖 About This Project

RippleWave Button is my second beginner project focused on creating engaging user interactions. This project helped me learn:
- Advanced CSS pseudo-elements (::before)
- CSS custom properties (CSS variables)
- JavaScript mouse event handling
- Dynamic styling with `setProperty()`
- Creating smooth animations with transitions

✨ Features

- **Mouse-Position Tracking**: Ripple starts exactly where you hover
- **Smooth Animation**: CSS transitions create fluid motion
- **Responsive Effect**: Works on any button size
- **Modern Design**: Clean styling with shadows and rounded corners
- **Reusable Component**: Easy to implement in any project

🛠️ Technologies Used

- **HTML5**: Semantic button structure
- **CSS3**: Custom properties, pseudo-elements, transitions
- **Vanilla JavaScript**: Event listeners, DOM manipulation

🎯 How It Works

1. **Mouse Detection**: JavaScript tracks mouse position on hover
2. **CSS Variables**: Dynamic `--xPos` and `--yPos` values set
3. **Pseudo-Element**: `::before` element positioned at mouse coordinates
4. **Animation**: Circle expands from 0px to 300px on hover
5. **Visual Effect**: Creates ripple wave emanating from touch point

🧠 What I Learned

- Using `event.pageX` and `event.pageY` for mouse coordinates
- CSS custom properties with JavaScript `setProperty()`
- Pseudo-elements for decorative effects
- `position: relative` and `overflow: hidden` for containment
- `z-index` for proper layering
- Transform `translate(-50%, -50%)` for perfect centering
