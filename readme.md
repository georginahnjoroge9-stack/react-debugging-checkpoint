Using the ⚛️ Components tab, I inspected the App component and observed the following:

The App component is rendered as the root component.

No props were passed to the component, which is expected for a top-level component.

The component state contains:

A person object with fullName, bio, imgSrc, and profession.

A boolean shows used for conditional rendering.

A timer value that increments every second.

The shows state was toggled using React Developer Tools and the UI updated instantly.

The timer value confirmed that the lifecycle method componentDidMount and setInterval are functioning correctly.

Are There Any Errors Here?

 No
This is a fully working and correct setup

Author
Nmae:Georgina Anne
Email:georginahnjoroge9@gmail.com