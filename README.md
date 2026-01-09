Nirmal UI Components

A small collection of reusable React components including buttons, icons, inputs, and form helpers.

Components
Component	Description
Button	Customizable button component
Icon	Render icons from lucide-react
IconButton	Button with an icon inside
FormInput	Input component connected to form state with validation
Input	Advanced input with password toggle and error handling
BaseInput	Simple input wrapper with forwardRef support
IsWhen	Conditional rendering helper
Installation
# Clone the repo
git clone https://github.com/yourusername/your-repo-name.git

# Install dependencies
npm install

Usage

Import the components you need:

import { Button, Icon, IconButton, FormInput, Input, BaseInput, IsWhen } from './components';

function App() {
  return (
    <div className="p-4 flex flex-col gap-4">

      <Button>Click Me</Button>

      <Icon name="Activity" size={24} />

      <IconButton name="Search" onClick={() => alert('Clicked!')} />

      <FormInput stateName="email" placeholder="Enter your email" />

      <Input type="password" placeholder="Enter password" />

      <BaseInput placeholder="Just a base input" />

      <IsWhen when={true}>
        {() => <p>This is visible because `when` is true</p>}
      </IsWhen>

    </div>
  );
}

Contribution

Contributions are welcome! Please open an issue or submit a pull request.

License

MIT License – see LICENSE file for details.
