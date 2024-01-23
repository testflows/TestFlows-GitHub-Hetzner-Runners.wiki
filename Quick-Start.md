Set environment variables corresponding to your GitHub repository and
Hetzner Cloud project.

``` {.bash}
export GITHUB_TOKEN=ghp_...
export GITHUB_REPOSITORY=testflows/testflows-github-hetzner-runners
export HETZNER_TOKEN=GJzdc...
```

Then, start the **github-hetzner-runners** program:

``` {.bash}
github-hetzner-runners
```

    07/22/2023 08:20:37 PM   INFO MainThread            main 🍀 Logging in to Hetzner Cloud
    07/22/2023 08:20:37 PM   INFO MainThread            main 🍀 Logging in to GitHub
    07/22/2023 08:20:37 PM   INFO MainThread            main 🍀 Getting repository testflows/testflows-github-hetzner-runners
    07/22/2023 08:20:37 PM   INFO MainThread            main 🍀 Creating scale-up services
    07/22/2023 08:20:37 PM   INFO MainThread            main 🍀 Creating scale-down services
    07/22/2023 08:20:38 PM   INFO   worker_2   create_server 🍀 Create server
    ...

Alternatively, you can pass the required options using the command line
as follows:

``` {.bash}
github-hetzner-runners --github-token <GITHUB_TOKEN> --github-repository <GITHUB_REPOSITORY> --hetzner-token <HETZNER_TOKEN>
```