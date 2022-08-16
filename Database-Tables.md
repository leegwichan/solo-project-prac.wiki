
![image](https://user-images.githubusercontent.com/44027393/184778831-a005c218-dea3-4bbc-be9f-05799a4fabd3.png)

```sql
CREATE TABLE `users` (
  `id` long PRIMARY KEY AUTO_INCREMENT,
  `name` varchar(255),
  `password` varchar(255),
  `created_at` timestamp,
  `last_modified_at` timestamp,
  `company_type_id` long,
  `company_location_id` long
);

CREATE TABLE `company_location` (
  `id` long PRIMARY KEY AUTO_INCREMENT,
  `country` varchar(255),
  `class1` varchar(255),
  `class2` varchar(255)
);

CREATE TABLE `company_type` (
  `id` long PRIMARY KEY AUTO_INCREMENT,
  `type` varchar(255)
);

ALTER TABLE `users` ADD FOREIGN KEY (`company_type_id`) REFERENCES `company_location` (`id`);

ALTER TABLE `users` ADD FOREIGN KEY (`company_location_id`) REFERENCES `company_type` (`id`);
```