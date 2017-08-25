# Standalone Objects

A **Task** is a thing that needs to be done. It can be completed by a single person, and has a creation date and a completion date. It has a list of Tags that apply to it -- both global tags created by us, and user tags created by users.

A Task can be standalone or belong to a **TaskGroup**. A TaskGroup is made up of a number of tasks, and has a start date and a completion date. Its tags are made up of the tags of the Tasks within it. A number of people can belong to a TaskGroup, *though it has only one owner, who created it and can delete it* (Not sure about this -Dan).

Tasks start out as INCOMPLETE. When finished, they are marked as COMPLETE and their completionDate is set. If un-completed, they are marked as INCOMPLETE again and the completionDate is zeroed.

A **User** is a user account owned by one person. It has an account creation date and a unique name (Maybe add a number after the name a la Blizzard, so if you're friends with Allan#01 you aren't fooled by AIIan#7000 -Dan). A User can be friends with *any number of people* (Maybe limit the free version? -Dan)

# Relationship Objects
User --> Friendship <-- User
The relationship between the users is separate from the actual user object, and has its own table.

# Table Schemas
## Users
We store the password hashed with SHA-512, so the password hash field is 128 chars

    CREATE TABLE users (
      id           BIGINT       NOT NULL AUTO_INCREMENT,
      username     VARCHAR(20)  NOT NULL,
      passHash     CHAR(128)    NOT NULL,
      passSalt     VARCHAR(20)  NOT NULL,
      email        VARCHAR(50)  NOT NULL,
      creationDate DATETIME     NOT NULL,
      isActive     TINYINT      NOT NULL,
      PRIMARY KEY(id)
    );

    CREATE TABLE userpreferences (
      id        BIGINT      NOT NULL,
      userId    BIGINT      NOT NULL,
      theme     INT         NOT NULL,
      timeZone  VARCHAR(64) NOT NULL,

      PRIMARY KEY(id),
      FOREIGN KEY (userId)
            REFERENCES users(id)
            ON DELETE CASCADE
    );

## Tasks
    CREATE TABLE tasks (
      id                  BIGINT       NOT NULL,
      title               VARCHAR(100) NOT NULL,
      description         VARCHAR(200),
      status              INT          NOT NULL,
      creationDate        DATETIME     NOT NULL,
      estimatedCompletion DATETIME,
      completionDate      DATETIME,
      tags                VARCHAR(100),
      PRIMARY KEY(id)
    );