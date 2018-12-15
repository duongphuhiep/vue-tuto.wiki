See also: https://github.com/duongphuhiep/vue-tuto/blob/master/standalone/08.components-slot.html

# Child component: `SlotDemo`

* The `SlotDemo` component expects some contents from the parent component (the consumer), it will distribute them into
  * a "notification slot", a "header slot", a "footer slot", "default slots"
  * and a "special slot" which expose some of its private data to the consumer, allowing the consumer to display the special content with private data differently than the default displaying.

* The "default slot" appeared 2 times so the default content (given by the consumer) will be duplicated

**SlotDemo.vue**
```html
<template>
  <div>
    <div class="notification">
      <slot name="notification">Place holder for notification</slot>
    </div>
    <p class="header">
      <slot name="header">Place holder for "header" content</slot>
    </p>
    <div class="main">
      <slot>Place holder for default content</slot>
    </div>
    <div class="duplicate-main">
      <slot>Place holder for default content: the default content will be duplicated here</slot>
    </div>
    <p>
      <slot name="special" :privateData="{action, person}">Private data: {{action}} {{person}}</slot>
    </p>
    <p class="footer">
      <slot name="footer">Place holder for "footer" content</slot>
    </p>
  </div>
</template>
<script>
export default {
  data() {
    return {
      action: "Wave",
      person: "Hiep"
    };
  }
};
</script>
```

# Consumer - parent component

Here how we will use (consume) the above `SlotDemo` component:

* we provide content to the "header slot", the "footer slot" in random order
* we provide 2 different content to the "header slot" => `SlotDemo` consumes both
* we didn't provide content for the "notification slot" => `SlotDemo` displays the pre-defined content
* In the "special slot", thanks to `slot-scope` => the private data of the child component are accessible from the parent component => we take advantage of it to change the "look" of the "special slot"

```html
<template>
  <div>
    <SlotDemo>
      <div slot="header">
        <h1>Big header</h1>
        <i>Big header is distributed to the "header" slot</i>
      </div>
      <div slot="footer">
        <h1>Big footer</h1>
      </div>
      <div slot="header">
        <p>Second header</p>
        <i>The second header is declared after the footer But it will still be displayed above the footer</i>
      </div>
      <hr>
      <p>I'm the main and default content. I won't be distributed to any named slot</p>
      <hr>
      <div slot="special" slot-scope="{privateData}">
        This is the private data of the child component accessible from the parent consumer:
        <b>{{privateData.action}} to {{privateData.person}}</b>
      </div>
    </SlotDemo>
  </div>
</template>
```

# Result

![image](https://user-images.githubusercontent.com/1638594/50048120-6a636680-00c4-11e9-8a10-724286974687.png)

