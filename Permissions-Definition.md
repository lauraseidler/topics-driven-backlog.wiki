### Definition of Actions
:manage => [:create, :read, :update, :delete]


### Permission Table

| Action | Entity | Condition |
| ------ | ------ | ------ |
| :manage | Course | ```instructors.include(current_user)``` |
| :read | Course | ```is_logged_in(current_user)``` |
| :manage | Topic, Sprint | ```course.instructors.include(current_user)``` |
| :read | Topics, Sprint | ```is_logged_in(current_user)``` |
| :manage | Project | ```users.include(current_user)``` |
| :read | Project | ```course.instructors.include(current_user)``` |
| :manage | Story | ```project.users.include(current_user)``` |
| :read | Story | ```project.course.instructors.include(current_user)``` |
| :manage | Membership | ```users.include(current_user)``` |
| :read | Membership | ```project.course.instructors.include(current_user)``` |