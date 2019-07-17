# Flow

## Cập nhật trello

- Nhận task trên trello.
- Chuyển task được assign sang tab `In-progress`

**Chú ý:**
Làm task nào hoàn thành xong task đấy rồi chuyển sang task khác. Nếu task nào đang chờ confirm thì kéo sang tab `Pending`, sau đó chọn task khác rồi làm tiếp.

## Tạo branch

- Pull code từ branch develop trước khi tạo branch mới.
- Tách code từ branch develop theo quy tắc `dev-{task_id}-{feature_name|bug_name}`.
  - `task_id` chính là card number của 1 card trên trello.
  - `feature_name|bug_name` là tóm tắt nội dung chính của task.
- Branch name tối đa 100 ký tự.

![](https://github.com/dungvt9691/vue-init/blob/master/git-flow/trello.png?raw=true)

Ví dụ: `git checkout -b dev-1-integrate-api-for-create-domain-page`

## Push code

Code chỉ push lên branch tạo ở trên, theo quy tắc:

`git commit -m "[DEV-{task_id}]  | {Nội dung commit = tiếng anh}"`

Ví dụ: `git commit -m "[DEV-1] | Add login page"`

## Tạo merge request theo template bên dưới

- Tạo merge request tới branch `develop`.

- Assign cho người review (Default là leader, leader thì assign cho team members để review chéo).

- Chọn xoá branch sau khi merge.

### Template cho implement case

https://raw.githubusercontent.com/dungvt9691/vue-init/master/git-flow/MR_Implement.md

### Template cho fix bug case

https://raw.githubusercontent.com/dungvt9691/vue-init/master/git-flow/MR_FixBug.md

## Cập nhật trello

- Chuyển task được assign sang tab `Review`.
- Paste link `Merge Request` vừa tạo vào phần comment.
- Assign lại và thông báo cho người review.