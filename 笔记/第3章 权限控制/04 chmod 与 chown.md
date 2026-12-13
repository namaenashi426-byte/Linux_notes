## chmod命令

- **说明**：修改文件或文件夹的权限信息。注意，只有root用户和文件、文件夹所属用户可以修改对应文件和文件夹的权限。

	`chmod [-R ±r ±w ±x ±s] 权限 文件or文件夹`
- `-R` 选项：对文件夹内所有内容执行相同操作。
- **±r ±w ±x ±s** 选项：对全体或指定用户统一修改对应权限。
- 权限配置方式：
	- 字母式：**如u=rwx,g=rw,o=x**。其中，**u**代表“user”，**g**代表“group”，**o**代表“other”，**a**代表“all”。
	- 数字式：可按二进制规律记忆，**--x为1，-w-为2，r--为4**。因此，如751即为rwx，r-x，--x。

## chown命令

- **说明**：修改文件或文件夹的所属用户和用户组。注意，需要root权限。

	`chown [-R] 用户:用户组 文件or文件夹`
- `-R` 选项：对文件夹内所有内容执行相同操作。
- 用户和用户组使用“：”做分隔。

## 用户赋予家权限示例

```shell
mkdir -p /home/username
chown username:usergroup /home/username
chmod 700 /home/username
```