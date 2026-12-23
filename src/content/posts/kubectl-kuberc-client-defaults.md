---
title: "What kuberc Changes on a Kubernetes Operator’s Workstation"
description: "Stable kubectl preferences put confirmation prompts within reach. The recommended file can also change apply behavior for the same client."
excerpt: "Stable kubectl preferences put confirmation prompts within reach. The recommended file can also change apply behavior for the same client."
pubDate: "2026-12-23T09:00:00Z"
status: "published"
canonical_id: "2026-12-23-kubectl-kuberc-client-defaults"
cover_card: "https://media.techmindhub.cc/posts/kubectl-kuberc-client-defaults-card-web-v1.webp"
cover_hero: "https://media.techmindhub.cc/posts/kubectl-kuberc-client-defaults-infographic-web-v1.webp"
cover_og: "https://media.techmindhub.cc/posts/kubectl-kuberc-client-defaults-og-web-v1.jpg"
card_alt: "A transparent guard protects a purple confirmation key."
cover_alt: "A workstation with a deletion prompt and a separate automation environment illustrate local preferences."
domain: "software"
topic: "Developer tools"
tags: ["Kubernetes", "kubectl", "TechMindHub"]
source_url: "https://kubernetes.io/blog/2026/12/21/kubernetes-v1-38-kubectl-kuberc-stable/"
---

An operator demonstrates a safeguard to a colleague. A delete command lists the affected objects and waits for confirmation. The colleague uses the same cluster and account from a different workstation and sees no prompt. The two clients may be behaving exactly as configured.

On [December 21, 2026, Kubernetes SIG CLI](https://kubernetes.io/blog/2026/12/21/kubernetes-v1-38-kubectl-kuberc-stable/) described the graduation of kuberc to stable in Kubernetes 1.38. The [release record](https://kubernetes.io/releases/) dates 1.38.0 to December 16. The relevant version for this exercise is the kubectl binary on the machine issuing the command.

## What the recommended file changes

With kubectl 1.38 or later, run `kubectl kuberc view` in a clean test profile. When the file is missing, the documented flow offers to create it. Accepting that offer places recommended preferences in the user's home directory under `.kube/kuberc`. Review the resulting file before distributing it.

The example sets interactive deletion and server-side apply. Those settings deserve separate decisions. The first gives a human an opportunity to inspect the selected objects. The second changes how configuration updates are applied. A team looking only for a confirmation prompt can inadvertently change the behavior of a deployment command by accepting both recommendations.

SIG CLI documents a narrower way to set the deletion preference:

```sh
kubectl kuberc set --section defaults --command delete --option interactive=true
```

Use a disposable profile for the exercise. Inspect the effective preferences afterward and keep the intended configuration under review alongside workstation setup instructions.

## Reproduce the human and automated environments

Our acceptance test uses a disposable namespace with clearly named test objects. Compare two clients against that namespace, one with the reviewed profile and one with a clean home directory. On the interactive client, check the selected objects and decline the request. Verify that the objects remain. Record the client version and profile alongside the result.

Run the team's existing deployment test separately using its actual runner image, identity and home directory. Check for unexpected input requests, timeouts and changes in apply behavior. A runner inheriting an engineer's preferences can turn an unattended operation into a wait for input. Conversely, a clean runner may never see the prompt that a workstation user expects.

The engineering decision is which mistakes require a pause and which operations must be impossible for an identity. Put the pause where a person can act on it. Enforce mandatory restrictions through cluster authorization or admission controls and verify them independently. A local preference can improve one person's judgment without changing anyone else's permissions.
