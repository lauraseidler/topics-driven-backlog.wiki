### Definition of Actions
:manage => [:create, :read, :update, :delete]


### Permission Table
| Action | Entity | Condition |
| ------ | ------ | ------ |
| :manage | Course | ```instructor.include(current_user)``` |
| :read | Course | ```is_logged_in(current_user)``` |
| :manage | Project | ```users.include(current_user)``` |
| :read | Project | ```course.instructor === current_user``` |
| :manage | Story | ```project.users.include(current_user)``` |
| :read | Story | ```project.course.instructor === current_user``` |
| :manage | Membership | ```users.include(current_user)``` |
| :read | Membership | ```project.course.instructor === current_user``` |