# 🧾 MySQL SQL 语法手册

---

## 一、数据库和表

### 1. 创建数据库

```sql
CREATE DATABASE IF NOT EXISTS db_name CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
```

### 2. 使用数据库

```sql
USE db_name;
```

### 3. 删除数据库

```sql
DROP DATABASE IF EXISTS db_name;
```

### 4. 创建表

```sql
CREATE TABLE table_name (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

### 5. 修改表结构

```sql
ALTER TABLE table_name ADD age INT;
ALTER TABLE table_name MODIFY name VARCHAR(100);
ALTER TABLE table_name DROP COLUMN age;
```

### 6. 删除表

```sql
DROP TABLE IF EXISTS table_name;
```

---

## 二、数据操作（DML）

### 1. 插入数据

```sql
INSERT INTO table_name (name, age) VALUES ('Tom', 25);
```

### 2. 更新数据

```sql
UPDATE table_name SET age = 26 WHERE name = 'Tom';
```

### 3. 删除数据

```sql
DELETE FROM table_name WHERE name = 'Tom';
```

### 4. 查询数据

```sql
SELECT * FROM table_name;
SELECT name, age FROM table_name WHERE age > 20 ORDER BY age DESC LIMIT 10;
```

---

## 三、约束（Constraints）

```sql
-- 主键
id INT PRIMARY KEY

-- 自动增长
id INT AUTO_INCREMENT

-- 非空
name VARCHAR(50) NOT NULL

-- 默认值
created_at DATETIME DEFAULT CURRENT_TIMESTAMP

-- 唯一
email VARCHAR(100) UNIQUE

-- 外键
FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
```

---

## 四、视图（View）

### 创建视图

```sql
CREATE VIEW view_name AS
SELECT name, age FROM users WHERE age > 18;
```

### 更新视图

```sql
CREATE OR REPLACE VIEW view_name AS
SELECT name FROM users;
```

### 删除视图

```sql
DROP VIEW IF EXISTS view_name;
```

---

## 五、索引（Index）

```sql
-- 普通索引
CREATE INDEX idx_name ON users(name);

-- 唯一索引
CREATE UNIQUE INDEX idx_email ON users(email);

-- 删除索引
DROP INDEX idx_name ON users;
```

---

## 六、存储过程（Stored Procedure）

### 创建

```sql
DELIMITER //
CREATE PROCEDURE GetUserById(IN userId INT)
BEGIN
    SELECT * FROM users WHERE id = userId;
END //
DELIMITER ;
```

### 调用

```sql
CALL GetUserById(3);
```

### 删除

```sql
DROP PROCEDURE IF EXISTS GetUserById;
```

---

## 七、函数（Function）

### 创建

```sql
DELIMITER //
CREATE FUNCTION AddTwoNumbers(a INT, b INT)
RETURNS INT
DETERMINISTIC
BEGIN
    RETURN a + b;
END //
DELIMITER ;
```

### 调用

```sql
SELECT AddTwoNumbers(5, 10);
```

### 删除

```sql
DROP FUNCTION IF EXISTS AddTwoNumbers;
```

---

## 八、触发器（Trigger）

### 创建

```sql
DELIMITER //
CREATE TRIGGER before_insert_user
BEFORE INSERT ON users
FOR EACH ROW
BEGIN
    SET NEW.created_at = NOW();
END //
DELIMITER ;
```

### 删除

```sql
DROP TRIGGER IF EXISTS before_insert_user;
```

---

## 九、流程控制语句（在函数/过程/触发器中使用）

```sql
IF expr THEN ... END IF;

CASE var
    WHEN val1 THEN ...
    WHEN val2 THEN ...
    ELSE ...
END CASE;

WHILE condition DO
    -- loop body
END WHILE;

REPEAT
    -- loop body
UNTIL condition
END REPEAT;

LOOP
    -- loop body
    LEAVE label;
END LOOP;
```

---

## 十、事务控制

```sql
START TRANSACTION;

UPDATE account SET balance = balance - 100 WHERE id = 1;
UPDATE account SET balance = balance + 100 WHERE id = 2;

COMMIT;  -- 提交
-- ROLLBACK; -- 回滚
```
