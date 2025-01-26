# Component Test Harness

A component test harness provides an API to interact with a component without the need of depending on internal DOM and CSS implementation.

## Usage

- Get fixture loader

```ts
loader = TestbedHarnessEnvironment.loader(fixture);
```

- Get harness

```ts
const triggerHarness = await loader.getHarness(MenuTriggerHarness);
```

<details>
  <summary>Complete example</summary>

```ts
import { ComponentFixture, TestBed } from "@angular/core/testing";
import { AppComponent } from "./app.component";
import { TestbedHarnessEnvironment } from "@angular/cdk/testing/testbed";

import { HarnessLoader } from "@angular/cdk/testing";
import { MenuTriggerHarness } from "./menu/menu-trigger-harness.component";
import { MenuHarness } from "./menu/menu-harness.component";

describe("AppComponent", () => {
  let fixture: ComponentFixture<AppComponent>;
  let loader: HarnessLoader;
  let rootLoader: HarnessLoader;

  beforeEach(() => {
    TestBed.configureTestingModule({
      imports: [AppComponent],
    });

    fixture = TestBed.createComponent(AppComponent);
    loader = TestbedHarnessEnvironment.loader(fixture);

    rootLoader = TestbedHarnessEnvironment.documentRootLoader(fixture);
  });

  describe("Menu", () => {
    let consoleSpy: jest.SpyInstance;

    beforeEach(() => {
      consoleSpy = jest.spyOn(console, "log").mockImplementation();
    });

    it("should open and click menu", async () => {
      const triggerHarness = await loader.getHarness(MenuTriggerHarness);
      await triggerHarness.toggle();

      let menuHarness = await rootLoader.getHarnessOrNull(MenuHarness);

      expect(menuHarness).not.toBeNull();
      menuHarness = menuHarness!;

      const refresh = await menuHarness.getItem({ text: "Refresh" });
      await refresh.click();

      expect(consoleSpy).toHaveBeenCalledWith("refresh");

      menuHarness = await rootLoader.getHarnessOrNull(MenuHarness);
      expect(menuHarness).toBeNull();
    });
  });
});
```

</details>

[Reference](https://angular.dev/guide/testing/using-component-harnesses)

## Creating a component harness

### Basic harness

- Extend from `ComponentHarness` of `@angular/cdk/testing`
- Set `static hostSelector`

```ts
import { ComponentHarness } from "@angular/cdk/testing";

export class MenuTriggerHarness extends ComponentHarness {
  static hostSelector = ".cdk-menu-trigger";

  async toggle() {
    const trigger = await this.host();
    return trigger.click();
  }
}
```

### Adding filters

When a page contains multiple instances of the same component, you may want to select it specifically

- Extend `BaseHarnessFilters` from `@angular/cdk/testing`
- Implements on harness class a `static with` that returns a `HarnessPredicate`

```ts
// usage
loader.getHarness(MenuItemHarness.with({ text: "Refresh" }));

// implementation
export interface MenuItemHarnessFilters extends BaseHarnessFilters {
  text?: string | RegExp;
}

export class MenuItemHarness extends ComponentHarness {
  static hostSelector = ".cdk-menu-item";

  static with(
    options: MenuItemHarnessFilters
  ): HarnessPredicate<MenuItemHarness> {
    return new HarnessPredicate(MenuItemHarness, options).addOption(
      "text",
      options.text,
      (harness, text) => HarnessPredicate.stringMatches(harness.getText(), text)
    );
  }

  async getText(): Promise<string> {
    const host = await this.host();
    return host.text();
  }
}
```

[Reference](https://angular.dev/guide/testing/creating-component-harnesses)

## Gotchas

### Accessing elements outside of component's host

Usually pop-ups that attach to document's body

- You must use document's root loader to find it

```ts
rootLoader = TestbedHarnessEnvironment.documentRootLoader(fixture);
menuHarness = await rootLoader.getHarnessOrNull(MenuHarness);
```

References

- [Angular Docs](https://angular.dev/guide/testing/creating-component-harnesses#accessing-elements-outside-of-the-components-host-element)
  - The example approach is quite different but the idea is the same

### Change detection

By default, harness trigger change detection **before** reading DOM's state and **after** interacting with a DOM element.

[Reference](https://angular.dev/guide/testing/using-component-harnesses#interop-with-angular-change-detection)

# References

- [Angular official docs](https://angular.dev/guide/testing/component-harnesses-overview)
- [Angular CDK](https://material.angular.io/cdk/testing/overview)
