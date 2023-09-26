# Iterating through Normal Menus:
MenuIterator is the default Iterator of BaseMenu+ and BaseMenu is an Iterable<MenuItem>

Let's see how we can iterate through a Menu for example:
```java
for (MenuItem item : menu) {
    ...
}
```

Oh..
yeah let's see a more Interesting reason why MenuIterator exists instead of being a ListIterator<MenuItem>

```java
MenuIterator iterator = menu.iterator();

// other iterator variations
iterator = menu.iterator(IterationDirection.VERTICAL);
iterator = menu.iterator(6, 9, IterationDirection.BACKWARDS_HORIZONTAL); // goes 53, 52, 51, 50, 49, etc.

while (iterator.hasNext()) {
    Slot slot = iterator.nextSlot();
    MenuItem item = menu.getItem(slot);
    ...
}

// or just normal iteration
while (iterator.hasNext()) {
    MenuItem item = iterator.next();
    ...
}
```

now THIS is a more fun example of iteration in Woody.

We use a custom iterator so that we can add much more flexibility.

# Iterating through Paginated Menus

It's the same way, but iterating through certain pages can be a bit challenging.

I'm here to tell you; it's not.

it works the EXACT same way as MenuIterator but it's renamed to PageIterator and internally PageIterator uses Page instead of BaseMenu

```java
PageIterator iterator = menu.getPage(1 /* second */).iterator();

while (iterator.hasNext()) {
    MenuItem item = iterator.next();
    ...
}

// or just, you know
for (MenuItem item : menu.getPage(1)) {
    ...
}
```