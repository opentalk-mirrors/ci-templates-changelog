# Changelog CI Template

GitLab CI template that triggers a changelog preview for merge requests.

## Usage

Include the template in your project's `.gitlab-ci.yml`:

```yaml
steps:
  - lint # this step is needed

include:
  - project: 'opentalk/ci/templates/changelog'
    ref: v1
    file: '.gitlab-ci-template.yml'
```
