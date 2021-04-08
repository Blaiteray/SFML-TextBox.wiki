# `sdx::TextBox` class Reference

| Return type | Name and parameter | Description |
| --- | --- | --- |
|**void**| `TextBox()` | Default constructor. Creates an instance `TextBox` class. |
|**void**| `TextBox(float width, float height, flat positionX, float positionY, float borderThickness)` | Another `TextBox` constructor. First two parameters take `width` and `height`, second two take position of the upper-right corner of the textbox, and the last one takes the border `thickness`. |
|**void**| `draw(sf::RenderWindow & window)` | Takes the main `window` (object of `RenderWindow` class) as parameter. Place it inside the main event loop in order to draw the textbox in the window. |
|**void**| `handleEvent(sf::Event & event)` | Takes the instance `sf::Event` class inside the main event loop. Place this function inside `window.pollEvent(event)` loop in order to handle events related to this textbox. |
| `sf::String` | `getCurrentText()` | Returns the `text` inside the textbox. |
| `sf::String` | `getInput()` | Returns the inserted `text` after pressing `Enter`. |
|**void**| `setSize(float width, float height)` | Updates textbox size. |
|**void**| `setPosition(float positionX, float positionY)` | Updates position of upper-left corner of the textbox. |
|**void**| `setBorder(float thickness)` | Updates border thickness. |
