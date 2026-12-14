# openEHR content index

A nightly index of the openEHR templates and archetypes published in public
repositories on GitHub, GitLab and Codeberg, as one static JSON file:

**https://ehrfixian.github.io/openehr-content-index/index.json**

[openEHR Project Explorer](https://freshehr.github.io/openehr-project-explorer/) uses it
for its search and repository views. Any other tool may fetch it too: GitHub Pages
serves it to any site (CORS is open).

## Which repositories it covers

- Every public repository tagged with the topic `openehr-content` or
  `openehr-knowledge-resources`, on any of the three hosts.
- Plus the repositories listed in [`extra-repos.txt`](extra-repos.txt).

**To add a repository**, either tag it with one of the topics, or add its link to
`extra-repos.txt` in a pull request. A branch or folder link limits the index to
that branch or folder; the file explains the format. A change to the list starts
a build, so the repository appears within a few minutes of the merge.

## The file

```jsonc
{
  "schema": 1,                       // bumped when the shape changes
  "built": "2026-12-14T03:18:00Z",
  "language": "en",                  // names and descriptions are in this language, when the file has it
  "topics": ["openehr-content", "openehr-knowledge-resources"],
  "problems": ["…"],                 // what the last build could not read
  "repos": [
    {
      "host": "github", "owner": "…", "repo": "…", "ref": "main", "url": "…",
      "description": "…", "topics": ["…"], "stars": 3, "updated": "…",
      "listed": "topic",             // or "extra" (from extra-repos.txt)
      "dir": "templates",            // only when a folder link limited it
      "commit": "…",                 // the commit indexed
      "files": [
        // [path, name, description, keywords, purpose, root class]; trailing blanks dropped.
        // root class (COMPOSITION, OBSERVATION …) is for templates only.
        ["local/x.oet", "X", "…", "", "", "COMPOSITION"]
      ]
    }
  ]
}
```

## How it is built

[`build-index.mjs`](build-index.mjs) runs every night from
[a GitHub Action](.github/workflows/build.yml). It reads each file with openEHR Project
Explorer's own modules, from a checkout of that app, so the index and the explorer
always read files the same way. A repository whose latest commit hasn't changed keeps
its rows from the last build, so a nightly run takes a minute or two.

To build it locally:

```bash
git clone --depth 1 https://github.com/freshehr/openehr-project-explorer app
GITHUB_TOKEN=$(gh auth token) node --no-warnings build-index.mjs
```
