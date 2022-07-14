__NOTE: THE GITLAB SERVER HAS BEEN TAKEN OFFLINE - ALL CONTENT IS AVAILABLE AT: https://content.cruk.cam.ac.uk/jmlab/Gitlab/__

# Overview

The Marioni group has a dedicated GitLab server, accessible at https://jmlab-gitlab.cruk.cam.ac.uk.
This has three main purposes:

- As a mirror for the public Github repositories, in case of some catastrophic loss of data.
- As a secure location for private repositories, e.g., for dead unpublished projects.
- As a location for storing large files via Git-LFS.

# Using GitLab

Pushing to this repository is the same as pushing to Github, except that the `git remote` path has the form:

```
https://[gitlab-username]@jmlab-gitlab.cruk.cam.ac.uk/[groupname]/[reponame]
```

There is also a `cri.camres.org` version of this path that occasionally shows up in the automatically-generated documentation 
(e.g., when creating a new repository).
Do **not** use this.

Your GitLab username is **not** the same as your CI log-in.
A GitLab account must be set up separately by contacting the CI IT staff.

Different "groups" are available for different repository types, e.g., dead projects, published projects, software.
If you're making a new repository, study the labels to see which group is most appropriate.
In addition, please respect the following aesthetics:

- Each group has a specific Pokemon type scheme for the repository avatars - for example, software-related repositories have [water-type avatars](https://jmlab-gitlab.cruk.cam.ac.uk/software).
- When making a new group, the avatar for that group should be an image of the [Professor](https://myanimelist.net/character/41055/Hakase_Shinonome).

Mirroring a GitHub repository is as simple as adding a new `remote` and pushing to it.

Detailed instructions on using Git-LFS can be found [elsewhere](https://git-lfs.github.com/).

# Dealing with firewall problems

The CRUK CI firewall can occasionally cause problems when pushing to GitLab. 
For non-LFS uploads, this looks like:

```
$ git push
Enumerating objects: 358, done.
Counting objects: 100% (358/358), done.
Delta compression using up to 4 threads
Compressing objects: 100% (158/158), done.
Writing objects: 100% (358/358), 336.96 KiB | 336.96 MiB/s, done.
Total 358 (delta 179), reused 358 (delta 179)
error: RPC failed; HTTP 500 curl 22 The requested URL returned error: 500 Internal Server Error
fatal: the remote end hung up unexpectedly
fatal: the remote end hung up unexpectedly
Everything up-to-date
```

For LFS uploads, the upload will either stall if content type checks are enabled, or will fail like:

```
$ git config lfs.contenttype false # no content type checks.
$ git push 
Fatal error: Server error: https://jmlab-gitlab.cruk.cam.ac.uk/teaching/scTeachingFiles.git/gitlab-lfs/objects/c8c5a466496cf6e4a50d3f6cf203e729ca59737e744772f5f8ea25d3c2c490bc/29483   
error: failed to push some refs to 'https://jmlab-gitlab.cruk.cam.ac.uk/teaching/scTeachingFiles'
```

If you encounter these issues, submit a help ticket to CI's IT staff with a reproducible example involving the offending file(s). They are familiar with this problem and can usually resolve it quickly.
