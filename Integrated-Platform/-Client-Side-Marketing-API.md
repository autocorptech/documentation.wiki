# AskAva Marketing API

## Getting Started

To use the AskAva Marketing API, you must first have loaded the AskAva API.  The Marketing API is "global", so it can be used with either the bootstrap or the embed script on your page.  Directions on how to load these scripts would have come with the instructions on loading a CTA or an embedded form.

_Note: It doesn't matter if either of these scripts are loaded more than once_

## Marketing Campaigns

Marketing campaigns are usually tracked by some common parameters in the URL.  These following parameters will be extracted from the URL and attached to your leads, which will in turn be delivered through lead delivery/notification:

* `utm_campaign`
* `utm_source`
* `utm_medium`
* `utm_content`
* Parameters `s1` through `s5`

These can be used any way that you see fit; they are for your benefit only.  If additional parameters should be tracked, please let us know.

### Static Embeds

In most cases, the AskAva API scripts will handle loading these marketing parameters into the Widget automatically.  However, in the case of the "Static Embed", there is no supporting API script, so these parameters will need to be added to the `src` attribute on the `<iframe>` element manually.

The end result may look similar to this:

```html
<iframe src="https://widget.askava.ai/?<...other standard parameters...>&utm_campaign=1234567890"
    ...other standard attributes...
></iframe>
```

---
---

## App Lifecycle Events

A variety of events will be triggered throughout the lifecycle of the app.  You may attach "event listeners" to these via the Marketing API, so that you can use your own marketing pixels.

The available events are:

* `widgetOpened`: The consumer opened the modal (engaged with a CTA), or an embedded form loaded on the page
* `widgetClosed`: The consumer closed the modal (does not fire for embedded forms)
* `userEngaged`: The consumer interacted with the form (changed inputs)

* `partialLeadSubmit`: The consumer completed a portion of the app and their existing information was saved
* `creditToolSubmit`: The consumer submitted their PII in order to retrieve their credit score
* `creditAppSubmit`: The consumer filled out and submitted the additional information for a "Credit App"
* `tradeToolSubmit`: The consumer submitted their PII & Vehicle Information in order to retrieve a KBB trade-in value for their vehicle

* `creditReportReceived`: The consumer successfully received their credit report

## Attaching Event Listeners

You will need to create a function that will utilize the AskAva Marketing API to attach event listeners to the events listed above.  Attaching the event listeners is done with the `askAva.events()` method on the AskAva API.

You may create this function within a different `<script>` tag on your page:

```html
<script>
  function registerEvents() {
    askAva.events({
      widgetOpened: () => {
        console.log("Widget Opened");
      },
      widgetClosed: () => {
        console.log("Widget Closed");
      },
      userEngaged: () => {
          console.log("User engaged");
      },

      creditToolSubmit: () => {
        console.log("Credit Tool Submitted");
      },
      tradeToolSubmit: () => {
        console.log("Trade Tool Submitted");
      },
      creditAppSubmit: () => {
        console.log("Credit App Submitted");
      },

      partialLeadSubmit: () => {
        console.log("Partial Credit Lead Submitted");
      },

      creditReportReceived: () => {
        console.log("Credit Report Received");
      },
    })
  }
</script>
```

## Defining OnLoad Function

The AskAva API must have been successfully loaded before marketing event listeners can be attached.  To ensure it is available, you can attach an `onload` function using one of three different methods:

### The global `askAva` object

```html
<script>
  const askAva = window.askAva = (
     window.askAva || {}
  );
  askAva.onload = registerEvents;
</script>
<script
  src="https://assets.askava.ai/v2/api.js?widgetId=<your-widget-id>"
  type="application/javascript"
  async
  defer
></script>
```

### `onload` query parameter

When the api script is added with a `<script>` tag, you can use the `onload` query parameter to
register an `onload` function:

```html
<script
  src="https://assets.askava.ai/v2/api.js?widgetId=<your-widget-id>&onload=registerEvents"
  type="application/javascript"
  async
  defer
></script>
```

### `avaOnload` Attribute

The AskAva API script (`api.js`) will look for a custom attribute on the loading `<script>` tag.  This can be used if that loading `<script>` tag is inserted on the page dynamically:

```html
<script>
  (function() {
    const sc = document.createElement('script');
    sc.type = "application/javascript";
    sc.src = "https://assets.askava.ai/v2/api.js?widgetId=<your-widget-id>";

    // This attaches the function reference created earlier
    sc.avaOnload = registerEvents;
    document.head.appendChild(sc);
  })()
</script>
```

## Complete Examples

### Including the AskAva API statically

```html
<script>
  function registerEvents() {
    askAva.events({
      widgetOpened: () => {
        console.log("Widget Opened");
      },
      widgetClosed: () => {
        console.log("Widget Closed");
      },
      creditToolSubmit: () => {
        console.log("Credit Tool Submitted");
      },
      tradeToolSubmit: () => {
        console.log("Trade Tool Submitted");
      },
      creditReportReceived: () => {
        console.log("Credit Report Received");
      },
      creditAppSubmit: () => {
        console.log("Credit App Submitted");
      },
      partialLeadSubmit: () => {
        console.log("Partial Credit Lead Submitted");
      },      
    })
  }
</script>
<script
  src="https://assets.askava.ai/v1/bootstrap.js?widgetId=<your-widget-id>&onload=registerEvents"
  type="application/javascript"
  async
  defer
></script>
```

### Including the AskAva API dynamically

```html
<script>
  (function() {
    function registerEvents() {
      askAva.events({
        widgetOpened: () => {
          console.log("Widget Opened");
        },
        widgetClosed: () => {
          console.log("Widget Closed");
        },
        creditToolSubmit: () => {
          console.log("Credit Tool Submitted");
        },
        tradeToolSubmit: () => {
          console.log("Trade Tool Submitted");
        },
        creditReportReceived: () => {
          console.log("Credit Report Received");
        },
        creditAppSubmit: () => {
          console.log("Credit App Submitted");
        },
        partialLeadSubmit: () => {
          console.log("Partial Credit Lead Submitted");
        },        
      })
    }

    const askAva = window.askAva = (window.askAva || {});
    askAva.onload = registerEvents;

    const sc = document.createElement('script');
    sc.type = "application/javascript";
    sc.src = "https://assets.askava.ai/v2/api.js?widgetId=<your-widget-id>";
    document.head.appendChild(sc);
  })()
</script>
```

