I use the following hooks on my local environment.  Assumes that I have gulp installed globally using `npm i gulp -g`.

### `.git/hooks/pre-commit`

    #!/bin/sh
    gulp tidy

### `.git/hooks/pre-push`

    #!/bin/sh
    gulp lint
