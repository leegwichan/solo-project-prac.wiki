

![image](https://user-images.githubusercontent.com/44027393/184838350-ed0b6805-5f24-47ca-bca0-d0451df7fd3c.png)


https://dbdiagram.io/d

```sql
CREATE TABLE `member` (
  `user_id` long PRIMARY KEY AUTO_INCREMENT,
  `name` varchar(255),
  `password` varchar(255),
  `created_at` timestamp,
  `last_modified_at` timestamp,
  `company_type_id` long,
  `company_name` varchar(255),
  `company_location_id` long
);

CREATE TABLE `company_location` (
  `location_id` long PRIMARY KEY AUTO_INCREMENT,
  `country` varchar(255),
  `class1` varchar(255),
  `class2` varchar(255),
  `created_at` timestamp,
  `last_modified_at` timestamp
);

CREATE TABLE `company_type` (
  `company_type_id` long PRIMARY KEY AUTO_INCREMENT,
  `company_type` varchar(255),
  `created_at` timestamp,
  `last_modified_at` timestamp
);

ALTER TABLE `member` ADD FOREIGN KEY (`company_type_id`) REFERENCES `company_location` (`location_id`);

ALTER TABLE `member` ADD FOREIGN KEY (`company_location_id`) REFERENCES `company_type` (`company_type_id`);

```