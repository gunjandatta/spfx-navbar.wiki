### [[Previous Step|Step 1]]

# Configure Project

## [Update the SPFx Configuration](https://gunjandatta.github.io/extras/bs/spfx)

### config/config.json

Update the project configuration to set the gd-sprest and gd-sprest-bs library external library references, similar to the webpack configuration in the previous project. Since the gd-sprest-bs already contains the gd-sprest core library, we'll point both paths to the same file.

```
"externals": {
  "gd-sprest": {
    "path": "node_modules/gd-sprest-bs/dist/gd-sprest-bs.min.js",
    "globalName": "$REST"
  },
  "gd-sprest-bs": {
    "path": "node_modules/gd-sprest-bs/dist/gd-sprest-bs.min.js",
    "globalName": "$REST"
  }
}
```

## Create Test Page

Create a test page in your SharePoint Online site, and update the serve configuration with the link to your test page.

### config/serve.json

```
"serveConfigurations": {
  "default": {
    "pageUrl": "https://dattabase.sharepoint.com/sites/demo/SitePages/Custom-Ribbon-Demo.aspx",
    "customActions": {
      "5c0207e3-2909-49e1-a63c-7ed352750fbb": {
        "location": "ClientSideExtension.ApplicationCustomizer"
      }
    }
  },
  "navBar": {
    "pageUrl": "https://dattabase.sharepoint.com/sites/demo/SitePages/Custom-Ribbon-Demo.aspx",
    "customActions": {
      "5c0207e3-2909-49e1-a63c-7ed352750fbb": {
        "location": "ClientSideExtension.ApplicationCustomizer"
      }
    }
  }
}
```

### [[Next Step|Step 3]]