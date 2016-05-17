I use the following hooks on my local environment.  Assumes that I have gulp installed globally using `npm i gulp -g`.

### `.git/hooks/pre-commit`

Ensure code is consistent every commit.

    #!/bin/sh
    gulp tidy

### `.git/hooks/pre-push`

Ensure code quality is good every push.

    #!/bin/sh
    gulp lint
