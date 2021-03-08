## Storybook
The following section will describe how [Storybook](https://storybook.js.org/) can and should be used.

### Starting Storybooks
To start Storybooks
Launch your local instance of Storybook with:

```bash
yarn storybook
```

Then you can view your Storybook at http://localhost:6006

### Creating Storybooks

All storybooks should be saved in _src/stories/_. The file should be named _"Component name".stories.tsx_.
Import the component and the component's props, Meta and Story.

```typescript
import { Meta } from '@storybook/react/types-6-0';
import { Story } from '@storybook/react';
import ComponentName, { ComponentProps } from '../components/ComponentName';
```

The default export metadata controls how Storybook lists your stories and provides information used by addons. For example, here’s the default export for a story file `Component.stories.tsx`:

```typescript
export default {
    title: 'Component/ComponentName',
    component: ComponentName,
} as Meta;
```
There are multiple ways to create a story, so you may want to read the [documentation](https://storybook.js.org/docs/react/get-started/introduction).

A story is a function that describes how to render a component. One can have multiple stories per component. The simplest way to create stories is to render a component with different arguments multiple times.

```typescript
export const Primary: React.VFC<ComponentProps> = () => <Component background="#ff0" label="Button" />;
export const Secondary: React.VFC<ComponentProps> = () => <Component background="#ff0" label="😄👍😍💯" />;
export const Tertiary: React.VFC<ComponentProps> = () => <Component background="#ff0" label="📚📕📈🤓" />
```

You can also refine this pattern by defining a master template for a component’s stories that allows you to pass in args. This reduces the unique code you’ll need to write and maintain for each story.

```typescript
// We create a “template” of how args map to rendering
const Template: Story<ComponentProps> = (args) => <Component {...args} />;

// Each story then reuses that template
export const Primary = Template.bind({});
Primary.args = { background: 'red', label: 'Button' };

export const Secondary = Template.bind({});
Secondary.args = { background: 'green', label: '😄👍😍💯' };

export const Tertiary = Template.bind({});
Tertiary.args = { ...Primary.args, label: '📚📕📈🤓' };
```
You will be able to view the components in your Storybook at http://localhost:6006 now. 

Read more here: [How to write stories](https://storybook.js.org/docs/react/writing-stories/introduction).
