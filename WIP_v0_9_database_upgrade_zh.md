# v0.9 数据库更改

* 为 `cluster_task` 增加了 `user_id` 列, 带有索引, 表示该任务创建者; 此列可为空值 (默认值); 定制系统中可自行修改其约束
* 为 `cluster` 增加了 `creation` 列, 表示其创建时间

更新系统若手动更改数据表, 请在数据库中执行以下 SQL

    ALTER TABLE `cluster_task` ADD COLUMN `user_id` INT(11);
    CREATE INDEX `cluster_task_creator` ON `cluster_task` (`user_id`);

    ALTER TABLE `cluster` ADD COLUMN `creation` DATETIME NOT NULL;
    UPDATE `cluster` SET `creation` = NOW();
