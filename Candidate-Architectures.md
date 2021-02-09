This is where the architectures should go. An "architecture" here is a very simple high-level view of the system, in a basic building-block fashion. It is _not_ a design, which is a low-level breakdown of the exact implementation details for an architecture. Try to describe the components, how they interact, and how they achieve the requirements.

I'm not going to fill these in for real - that's up to the team, I'll just put some examples down. Obviously you can mix and match the frontend and backend components to come up with a whole host of different candidate architectures. I'm just trying to give you ideas about what constitutes an architecture.

Note that some of these are silly and would never work. That's okay! Write down as many as you want, and explain _why_ they're stupid in the trade study. It'll help catalyze the vision for the best architecture.

# Example Candidate 1
- Write the frontend in a web framework, run it on a NodeJS server locally
- Use the rocket pool backend to deploy the clients
- Use docker to host the ETH1 and ETH2 clients

# Example Candidate 2
- Write a desktop app in .NET with Avalonia as the UI framework
- Build the backend from scratch in the same app
- Don't use docker, deploy directly to the local system

# Example Candidate 3
- Write an Android / iOS app as the frontend
- Connect to a custom backend server that's running on the node machine
- Use docker for the ETH2 client, but install the ETH1 client locally