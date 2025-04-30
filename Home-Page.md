The home page provides an overview of the GermanHCI community, including information about various labs across Germany and CHI (Conference on Human-Computer Interaction).
* **Lab Locations:** The list of labs is updated automatically when a new lab is added to the German HCI Labs page. No manual updates are needed.
* **CHI Content Updates:** The only editable section is the CHI content. You can update the widgets that display CHI event details in the following file:
> 📄 File Path: pages/pages-root-footer/index.md


You can modify:
* **Title** of each widget
* **Link** to the corresponding CHI event page
* **Image** representing the event

Here’s an example of how the widgets are structured:

```
widget1:
  title: 'German HCI at CHI2024'
  url: '/editions/2024'
  image: '/chi_posters/CHI2024.png'

widget2:
  title: 'German HCI at CHI2023'
  url: '/editions/2023'
  image: '/chi_posters/CHI2023.png'

widget3:
  title: 'German HCI at CHI2022'
  url: '/editions/2022'
  image: '/chi_posters/CHI2022.jpg'
```