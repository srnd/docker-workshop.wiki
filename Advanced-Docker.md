**This document assumes you already have Docker installed. [Get it here.](https://www.docker.com/get-docker)**

## Docker API

Once you've learned [[the basics|Docker Basics]], there's still a lot more you can learn about Docker. One of those things is the Docker API. With it, you can programmatically provision containers, build images, or anything else you can do with the Docker CLI. In fact, the Docker CLI is actually just a Docker API client!

Why would you want to, though? Here are some example use cases:
- Creating one-off containers for stuff like database migrations
- Run untrusted code in a sandbox with [gVisor](https://github.com/google/gvisor)
- Monitor container health
- Scale containers on-the-fly

### As a sandbox

There are other reasons you might want to use the Docker API, but we'll be going over that second point - running untrusted code in a sandbox.

(**Note:** Docker containers are _not built to be sandboxes_, but they can come very close to being one with kernels like [gVisor](https://github.com/google/gvisor) and different configuration options. Generally, unless you know what you're doing, you shouldn't use Docker containers as sandboxes in a production environment.)

> **Protip:** The [documentation](https://docs.docker.com/engine/api/v1.37/) has a list of everything you can do with the Docker API.

For the purposes of this example, we'll be using the [`dockerode`](https://github.com/apocas/dockerode) library to talk to the API, but the examples should be easily portable to other libraries you might want to use.

Let's start with a simple example: creating a container with the `ubuntu` image, running the `uname -a` command inside of it and printing the output to the console.

```javascript
docker.run("ubuntu", [ "uname", "-a" ], process.stdout, (err, data, container) => {
  console.log("Container is done running!")
  container.remove()
})
```

When this is run, it should print the output of the `uname -a` command inside of our newly-created container and then `Container is done running!`.

During execution, this is what is happening:
- [A container is created via the API](https://docs.docker.com/engine/api/v1.37/#operation/ContainerCreate)
- [The container is started via the API](https://docs.docker.com/engine/api/v1.37/#operation/ContainerStart)
- The script attaches to the container's `STDOUT`
- When the container is done running, our callback is executed which prints "Container is done running!"
- [The container is removed via the API](https://docs.docker.com/engine/api/v1.37/#operation/ContainerDelete)

We can also provide extra parameters to the creation of the container. Let's repurpose our above example to give extra parameters to our container to make it more useful as a sandbox. But first, you should install [gVisor](https://github.com/google/gvisor) for extra security. (You can choose not to, but if you're actually going to use this in a real environment, then you probably should)

```javascript
docker.run("ubuntu", [ "uname", "-a" ], process.stdout, {
  User: "nobody",
  NetworkDisabled: true,
  HostConfig: {
    Memory: 67108864, // 64 MB
    MemorySwap: 67108864, // also 64 MB, disallow swap
    PidsLimit: 100, // 100 processes - prevent fork bombing
    Runtime: "runsc"
  }
}, (err, data, container) => {
  console.log("Container is done running!")
  container.remove()
})
```

These extra parameters show how flexible we can be with the API. You can see all the possible parameters for container creation [here](https://docs.docker.com/engine/api/v1.37/#operation/ContainerCreate) - they are very in-depth! A brief explanation of our parameters and why we added them:

- `User` - sets the user that the container will run as
  - We set this to `nobody` to prevent the user from modifying anything in the filesystem, among other things that might require `root`. Containers are run under `root` by default.
- `NetworkDisabled` - specifies if the container should have networking disabled
  - We disable networking so the user can't communicate with the outside world to e.g. create a bitcoin miner on our machine.
- `HostConfig.Memory` - specifies the max memory (RAM only) that the container can use
  - We set this to 67108864 bytes (64 MB) to prevent any absurd RAM usage on our host.
- `HostConfig.MemorySwap` - specifies the max memory (RAM + swap) that the container can use
  - We also set this to 64 MB because we don't want our container being able to use swap space, only RAM.
- `HostConfig.PidsLimit` - specifies the max number of PIDs a container can be assigned
  - We set this to a reasonable limit, 100, to prevent fork bombs or other malicious multi-thread processes.
- `HostConfig.Runtime` - specifies the runtime the container should use
  - We set this to `runsc`, gVisor's special runtime, to secure the container even more as a sandbox.

There are many other parameters you could possibly set to make the container more locked down, but this is just an example of how you can use the Docker API to do so. With these parameters set, however, it should be safe to run untrusted code/commands/whatever. I use this method (plus some other extra measures) in my [Telegram bot](https://t.me/CompileBot) that compiles code on-the-fly.

> **Did you know?** [Cloud9](https://c9.io) uses the Docker API to dynamically create containers for users' workspaces.

From here, you might want to experiment and see what else you can do with the Docker API, since this still isn't very useful as it's only running the `uname -a` command.