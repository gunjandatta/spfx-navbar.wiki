### [[Previous Step|Step 2]]

# Code Solution

Now that we have created and configured the project, it's time for the fun stuff...the code.

## Import Libraries

### Placeholder Components

To create a header/footer placeholder, we will need to import the required components from the application base. Update the existing import statement, and add the place holder components.

```
import {
  BaseApplicationCustomizer,
  PlaceholderContent,
  PlaceholderName
} from '@microsoft/sp-application-base';
```

### Bootstrap Components

The [gd-sprest-bs](https://gunjandatta.github.io/extras/bs) library extends the Bootstrap framework and includes the components designed for SharePoint. Import the components for creating the navigation bar.

```
import { Components } from "gd-sprest-bs";
```

## Navigation Bars

### Update onInit Event

Replace the initialization event to render the navbars.

```
@override
public onInit(): Promise<void> {
  Log.info(LOG_SOURCE, `Initialized ${strings.Title}`);

  // Handle possible changes on the existence of placeholders
  this.context.placeholderProvider.changedEvent.add(this, this.renderNavbars);

  // Render the navbars
  this.renderNavbars();

  return Promise.resolve();
}
```

### Create Render Method

#### Global Variable

We will create global variable as a reference to the header and footer placeholders.

```
// Global Variables
private _footer: PlaceholderContent = null;
private _header: PlaceholderContent = null;
```

#### Render Method

Create the renderNavbars method to create the bootstrap navbars.

```
// Method to render the nav bars
private renderNavbars() {
  // See if the header doesn't exist
  if (!this._header) {
    // Create the header
    this._header = this.context.placeholderProvider.tryCreateContent(PlaceholderName.Top);

    // Render the top navbar
    Components.Navbar({
      brand: "Organization XYZ",
      el: this._header.domElement,
      items: [
        { text: "News", items: [{ text: "Link 1" }, { text: "Link 2" }, { text: "Link 3" }] },
        { text: "Projects", items: [{ text: "Link 1" }, { text: "Link 2" }, { text: "Link 3" }] },
        { text: "Misc", items: [{ text: "Link 1" }, { text: "Link 2" }, { text: "Link 3" }] }
      ],
      searchBox: {
        placeholder: "My Custom Search"
      }
    });
  }

  // See if the footer doesn't exist
  if (!this._footer) {
    // Create the footer
    this._footer = this.context.placeholderProvider.tryCreateContent(PlaceholderName.Bottom);

    // Render the bottom navbar
    Components.Navbar({
      brand: "Organization XYZ",
      el: this._footer.domElement,
      searchBox: {
        placeholder: "My Custom Search"
      }
    });
  }
}
```

### [[Next Step|Step 4]]
