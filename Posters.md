# The posters folder
Every poster is coded and built in its own Typescript file to keep the application as structured as possible. Every poster extends from `BasePoster.ts`. 

# BasePoster.ts

## Variables
Every Poster has at least the following variables:
* `name: string` The name of the Poster. This variable is used to better distinguish different posters, but has no "visible" use.
* `timeout: number` The number of seconds that the poster should be shown on the screen.
* `label: string` The string that should be shown in the bottom InfoBar.
* `footer: 'full' | 'minimal'` The size that the footer should be. It can be either fully drawn or minimal. The differences will be explained in the [InfoBar.ts](InfoBar.ts) wiki page.

## Functions
Every Poster also has two functions that need to be implemented. When these functions will be called exactly, will be explained in the [Carousel.ts](Carousel.ts) wiki page.
* `preLoad(): void` This function should do as much pre-work to draw the Poster on the screen. This function is called when the predecessing poster is shown. Preloading makes loading the visuals faster, so it is used to for example download or preload an image. Some posters also use it to 
* `draw(contentBox: HTMLElement): void` This function draws the poster into the passed `contentBox`. It is important to keep processing here as little as possible, so the poster will be drawn as fast as possible 
* `constructor` Well, we need to initialize above variables right?

# AgendaPoster
This poster is used to show the upcoming activities on screen. During preload it gets all upcoming activities from the GEWIS website and saves the first four in the `activities` array. This list is then drawn on the screen with special HTML formatting.

# ExternalPoster
This poster is used for "simple" iframes. The poster is bascially a fullscreen iframe with the InfoBar on top. 

The only extra variable that this class contains is the `sourceUrl: string`. This is the URL to the webpage that should be drawn on screen.

# ImagePoster
This poster is used to draw images on the screen. This class has three extra variables:
* `sourceUrls: string[]` In this case, the sourceUrl is an array of strings instead of a single string. This allows to select a random poster from a set of images (see the `preLoad` function as well). 
* `shouldUseBaseUrl: boolean` Unfortunately, the new TVPC Poster script still requires some legacy PHP code. This code needs to be accessed here, so the baseUrl of the back-end should be left out in some cases. By default, this variable is `true`, because only the hardcoded initialization and crash poster have a locally stored image.
* `image: Image` The `preLoad` function stores the image here, so it can be accessed in the `draw` function.

# InfimaPoster
This poster gets an infima from the GEWIS server during preload and saves it in the `parsedInfima` string. This string also contains the processing already, so it can be drawn faster. 

# LogoPoster
Well, it does what it says. It displays the GEWIS logo, which is stored locally, on screen.

# PhotoPoster
This poster is used to draw posters on the screen. Even though its functionality looks really similar to the Image poster, it has a different method of getting its images and it has its own layout, so therefore it is its own class.

This poster has similar variables to the ImagePoster, but it also has a `posterNr` variable. This number is used to distinguish between different ImagePosters. Each ImagePoster has its own set of albums from where photos should be taken. The front-end cannot select any albums or images, because that would allow a malicious user to gain access to all photo albums. This number is equal to the index of this poster in the list of all posters.

# TrainPoster
The final poster of this list is used to show all departing trains. In the preload, the list of departing trains is fetched from the backend. This list is then beautifully shown in a scrolling list on screen when the poster is drawn.