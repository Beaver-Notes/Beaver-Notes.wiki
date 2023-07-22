## Contributing Code

We welcome code contributions from developers who want to enhance Beaver Notes. To contribute code, please follow these steps:

1. Fork the Beaver Notes Repository:
* Fork the Beaver Notes repository from GitHub to your own GitHub account.
2. Create a New Branch:
* Create a new branch in your forked repository to work on your code changes.
3.Make Code Changes:
* Make your code changes and ensure they adhere to our coding standards and guidelines.
4. Commit and Push Changes:
* Write clear and concise commit messages for each of your code changes.
* Push your branch to your forked repository.
5. Create a Pull Request (PR):
* Create a pull request (PR) from your branch to the main Beaver Notes repository.
* Provide a detailed description of your changes in the PR, including the problem you're addressing and the solution you're proposing.

## Setting Up the Development Environment

Before you can contribute to Beaver Notes, you'll need to set up your development environment. Follow these steps to get started:

1. Clone the Repository:
* First, you'll need to clone the Beaver Notes repository from GitHub to your local machine. Open a terminal or command prompt and run the following command:

`git clone https://github.com/Daniele-rolli/Beaver-Notes.git`
* This will create a local copy of the repository on your machine.
2. Install Dependencies:
* Navigate to the project directory using the terminal:

`cd Beaver-Notes`
* Now, install the required dependencies using yarn. Ensure that you have Node.js (version 14 or higher), npm, and yarn installed before running the following command:

`yarn install`
* This will download and install all the necessary packages and dependencies specified in the package.json file.
## Building the Application

Before submitting your pull request, build the whole application using the following commands:

* To build the application for x64 architecture, run the following command:

`yarn build && yarn electron-builder build --config electron-builder.config.js --mac --windows --x64`

* To build the application for arm64 architecture, run the following command:

`yarn build && yarn electron-builder build --config electron-builder.config.js --mac --windows --arm64`

These commands will build the Beaver Notes application for the specified architecture and create the distribution packages for macOS and Windows.

## Resources for New Contributors

If you're new to contributing to open-source projects or need help getting started with Beaver Notes, here are some resources to assist you:

* Review the Contributing Guidelines for more detailed instructions on how to contribute to Beaver Notes.
* Join our community forums or chat channels to connect with other contributors and seek guidance from experienced members.
* Take a look at the existing issues and feature requests in the issue tracker to find areas where you can contribute.
* Attend our regular contributor meetings or online events to collaborate with the community and learn more about ongoing projects.
 We appreciate your contributions to Beaver Notes and look forward to your involvement in improving the app. Thank you for your support!

[Follow us on Mastodon](https://chat.openai.com/link-to-mastodon-profile) | [Join our subreddit](https://chat.openai.com/link-to-reddit-profile)

### Disclaimer:
Please be aware that building the macOS version of Beaver Notes (.app bundle) can only be performed on a Mac due to limitations in Electron. The Windows version (exe installer) can be built on non-Mac platforms successfully. If you are using a non-Mac platform, you can still contribute to Beaver Notes by testing and developing features for the Windows version.
