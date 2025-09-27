# Illinois Valley Ragdolls Website

## How to Add Your Ragdoll Photos

### Images Directory Structure
Place your photos in the `images` folder with the following naming convention:

#### Parent Cats:
- `parent-male-1.jpg` - For King Leo (or your male breeding cat)
- `parent-female-1.jpg` - For Princess Luna (or your first female breeding cat)
- `parent-female-2.jpg` - For Lady Bella (or your second female breeding cat)

#### Available Kittens/Cats:
- `kitten-1.jpg` - First available kitten
- `kitten-2.jpg` - Second available kitten  
- `kitten-3.jpg` - Third available kitten
- Continue with `kitten-4.jpg`, `kitten-5.jpg`, etc. for additional cats

### Photo Requirements:
- **Format**: JPG or PNG
- **Size**: Recommended minimum 600x400 pixels
- **Quality**: High resolution for best display
- **Orientation**: Can be portrait or landscape - the CSS will handle the display

### To Update Cat Information:
1. Open `index.html` in any text editor
2. Find the cat cards in the "Available Cats" section
3. Update the names, ages, colors, and descriptions
4. Change the availability status from "Available" to "Reserved" when needed

### To Add More Cats:
Copy this HTML structure and paste it inside the `cats-grid` div:

```html
<div class="cat-card">
    <div class="cat-image">
        <img src="images/kitten-X.jpg" alt="Available Ragdoll Kitten">
    </div>
    <div class="cat-info">
        <h3>Cat Name</h3>
        <p class="cat-details">Age • Color Pattern</p>
        <p>Description of the cat's personality and traits.</p>
        <span class="availability-status">Available</span>
    </div>
</div>
```

Replace X with the next number and update all the information.

### Website Features:
- **Responsive Design**: Works on desktop, tablet, and mobile
- **Smooth Navigation**: Click navigation menu to jump to sections
- **Professional Layout**: Clean, elegant design perfect for a cattery
- **Easy to Update**: Simple HTML structure for adding/removing cats
- **Contact Information**: Prominently displays your phone number and Facebook page

### To View Your Website:
Simply double-click the `index.html` file to open it in your web browser.

### Color Scheme:
The website uses warm, earth tones that complement ragdoll cats:
- Brown/tan header and accents
- Cream/beige backgrounds
- White content areas
- Professional typography

Enjoy your new website! 🐱
