# 🗄️ Database Schema

Struktur database lengkap Website Desa Karangrejo dengan penjelasan setiap tabel dan relationship.

## 🎯 Overview

Database menggunakan **MySQL 8.0+** dengan engine **InnoDB** untuk semua tabel. Struktur dirancang untuk mendukung multi-user content management dengan sistem role dan permission yang fleksibel.

## 📊 Database Schema Diagram

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│    Users    │────│    Posts    │────│ Categories  │
│             │    │             │    │             │
│ - id        │    │ - id        │    │ - id        │
│ - name      │    │ - title     │    │ - name      │
│ - email     │    │ - content   │    │ - slug      │
│ - password  │    │ - user_id   │    │ - type      │
│ - role      │    │ - category_id│   │ - parent_id │
└─────────────┘    └─────────────┘    └─────────────┘
       │                   │
       │            ┌─────────────┐
       │            │   Gallery   │
       │            │             │
       │            │ - id        │
       │            │ - title     │
       │            │ - image     │
       │            │ - category_id│
       │            └─────────────┘
       │
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│Model_has_   │    │    Roles    │────│Permissions  │
│Permissions  │    │             │    │             │
│             │    │ - id        │    │ - id        │
│ - role_id   │    │ - name      │    │ - name      │
│ - permission│    │ - guard_name│    │ - guard_name│
└─────────────┘    └─────────────┘    └─────────────┘

┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│Village_Data │    │Village_Data │    │   Pages     │
│             │    │   Types     │    │             │
│ - id        │    │             │    │ - id        │
│ - title     │    │ - id        │    │ - title     │
│ - value     │    │ - name      │    │ - content   │
│ - type_id   │    │ - icon      │    │ - slug      │
└─────────────┘    └─────────────┘    └─────────────┘

┌─────────────┐    ┌─────────────┐    ┌──────────────┐
│Announcements│    │Contact_     │    │Activity_Log  │
│             │    │Messages     │    │              │
│ - id        │    │             │    │ - id         │
│ - title     │    │ - id        │    │ - log_name   │
│ - content   │    │ - name      │    │ - description│
│ - type      │    │ - email     │    │ - subject    │
│ - is_active │    │ - message   │    │ - causer     │
└─────────────┘    └─────────────┘    └──────────────┘

┌─────────────┐
│   Settings  │
│             │
│ - id        │
│ - key       │
│ - value     │
│ - type      │
└─────────────┘
```

## 📋 Detailed Table Structures

### 👥 Users Table
```sql
CREATE TABLE `users` (
    `id` BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    `name` VARCHAR(255) NOT NULL,
    `email` VARCHAR(255) UNIQUE NOT NULL,
    `email_verified_at` TIMESTAMP NULL,
    `password` VARCHAR(255) NOT NULL,
    `avatar` VARCHAR(500) NULL,
    `phone` VARCHAR(20) NULL,
    `address` TEXT NULL,
    `is_active` TINYINT(1) DEFAULT 1,
    `last_login_at` TIMESTAMP NULL,
    `remember_token` VARCHAR(100) NULL,
    `created_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    `updated_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    INDEX `idx_users_email` (`email`),
    INDEX `idx_users_active` (`is_active`),
    INDEX `idx_users_last_login` (`last_login_at`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

**Field Descriptions:**
- `id`: Primary key, auto increment
- `name`: Nama lengkap user
- `email`: Email unique untuk login
- `email_verified_at`: Timestamp verifikasi email
- `password`: Password yang di-hash dengan bcrypt
- `avatar`: Path ke file foto profil
- `phone`: Nomor telepon (opsional)
- `address`: Alamat lengkap (opsional)
- `is_active`: Status aktif user (1=aktif, 0=nonaktif)
- `last_login_at`: Timestamp login terakhir

### 📝 Posts Table
```sql
CREATE TABLE `posts` (
    `id` BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    `title` VARCHAR(500) NOT NULL,
    `slug` VARCHAR(600) UNIQUE NOT NULL,
    `excerpt` TEXT NULL,
    `content` LONGTEXT NOT NULL,
    `featured_image` VARCHAR(500) NULL,
    `status` ENUM('draft', 'published', 'archived') DEFAULT 'draft',
    `meta_description` VARCHAR(160) NULL,
    `meta_keywords` VARCHAR(255) NULL,
    `views` BIGINT UNSIGNED DEFAULT 0,
    `reading_time` INT UNSIGNED NULL COMMENT 'in minutes',
    `is_featured` TINYINT(1) DEFAULT 0,
    `published_at` TIMESTAMP NULL,
    `category_id` BIGINT UNSIGNED NOT NULL,
    `user_id` BIGINT UNSIGNED NOT NULL,
    `created_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    `updated_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    INDEX `idx_posts_status` (`status`),
    INDEX `idx_posts_published` (`published_at`),
    INDEX `idx_posts_category` (`category_id`),
    INDEX `idx_posts_user` (`user_id`),
    INDEX `idx_posts_featured` (`is_featured`),
    INDEX `idx_posts_views` (`views`),
    FULLTEXT `idx_posts_search` (`title`, `content`),
    
    FOREIGN KEY (`category_id`) REFERENCES `categories`(`id`) ON DELETE RESTRICT,
    FOREIGN KEY (`user_id`) REFERENCES `users`(`id`) ON DELETE RESTRICT
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

**Field Descriptions:**
- `title`: Judul post (max 500 karakter)
- `slug`: URL-friendly identifier, auto-generated dari title
- `excerpt`: Ringkasan singkat untuk preview
- `content`: Isi lengkap post (LONGTEXT untuk artikel panjang)
- `featured_image`: Path ke gambar utama
- `status`: Status publikasi (draft/published/archived)
- `meta_description`: Meta description untuk SEO
- `meta_keywords`: Meta keywords untuk SEO
- `views`: Jumlah kali dilihat
- `reading_time`: Estimasi waktu baca dalam menit
- `is_featured`: Apakah post ditampilkan di featured section

### 🏷️ Categories Table
```sql
CREATE TABLE `categories` (
    `id` BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    `name` VARCHAR(255) NOT NULL,
    `slug` VARCHAR(300) UNIQUE NOT NULL,
    `description` TEXT NULL,
    `image` VARCHAR(500) NULL,
    `color` VARCHAR(7) DEFAULT '#3B82F6' COMMENT 'hex color code',
    `icon` VARCHAR(100) NULL COMMENT 'icon class name',
    `type` ENUM('post', 'page', 'gallery') DEFAULT 'post',
    `parent_id` BIGINT UNSIGNED NULL,
    `sort_order` INT UNSIGNED DEFAULT 0,
    `is_active` TINYINT(1) DEFAULT 1,
    `seo_title` VARCHAR(60) NULL,
    `seo_description` VARCHAR(160) NULL,
    `created_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    `updated_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    INDEX `idx_categories_type` (`type`),
    INDEX `idx_categories_parent` (`parent_id`),
    INDEX `idx_categories_active` (`is_active`),
    INDEX `idx_categories_sort` (`sort_order`),
    
    FOREIGN KEY (`parent_id`) REFERENCES `categories`(`id`) ON DELETE SET NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

### 📄 Pages Table
```sql
CREATE TABLE `pages` (
    `id` BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    `title` VARCHAR(500) NOT NULL,
    `slug` VARCHAR(600) UNIQUE NOT NULL,
    `content` LONGTEXT NOT NULL,
    `excerpt` TEXT NULL,
    `featured_image` VARCHAR(500) NULL,
    `template` VARCHAR(100) DEFAULT 'default',
    `status` ENUM('draft', 'published', 'archived') DEFAULT 'draft',
    `meta_description` VARCHAR(160) NULL,
    `meta_keywords` VARCHAR(255) NULL,
    `views` BIGINT UNSIGNED DEFAULT 0,
    `is_homepage` TINYINT(1) DEFAULT 0,
    `show_in_menu` TINYINT(1) DEFAULT 1,
    `menu_order` INT UNSIGNED DEFAULT 0,
    `published_at` TIMESTAMP NULL,
    `user_id` BIGINT UNSIGNED NOT NULL,
    `created_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    `updated_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    INDEX `idx_pages_status` (`status`),
    INDEX `idx_pages_homepage` (`is_homepage`),
    INDEX `idx_pages_menu` (`show_in_menu`, `menu_order`),
    INDEX `idx_pages_user` (`user_id`),
    
    FOREIGN KEY (`user_id`) REFERENCES `users`(`id`) ON DELETE RESTRICT
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

### 🖼️ Gallery Table
```sql
CREATE TABLE `galleries` (
    `id` BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    `title` VARCHAR(255) NOT NULL,
    `description` TEXT NULL,
    `image` VARCHAR(500) NOT NULL,
    `thumbnail` VARCHAR(500) NULL,
    `alt_text` VARCHAR(255) NULL,
    `file_size` BIGINT UNSIGNED NULL COMMENT 'in bytes',
    `dimensions` VARCHAR(20) NULL COMMENT 'width x height',
    `category_id` BIGINT UNSIGNED NULL,
    `sort_order` INT UNSIGNED DEFAULT 0,
    `is_active` TINYINT(1) DEFAULT 1,
    `uploaded_by` BIGINT UNSIGNED NOT NULL,
    `created_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    `updated_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    INDEX `idx_galleries_category` (`category_id`),
    INDEX `idx_galleries_active` (`is_active`),
    INDEX `idx_galleries_sort` (`sort_order`),
    INDEX `idx_galleries_user` (`uploaded_by`),
    
    FOREIGN KEY (`category_id`) REFERENCES `categories`(`id`) ON DELETE SET NULL,
    FOREIGN KEY (`uploaded_by`) REFERENCES `users`(`id`) ON DELETE RESTRICT
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

### 📢 Announcements Table
```sql
CREATE TABLE `announcements` (
    `id` BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    `title` VARCHAR(255) NOT NULL,
    `content` TEXT NOT NULL,
    `type` ENUM('info', 'warning', 'danger', 'success') DEFAULT 'info',
    `priority` ENUM('low', 'medium', 'high', 'urgent') DEFAULT 'medium',
    `is_active` TINYINT(1) DEFAULT 1,
    `show_on_homepage` TINYINT(1) DEFAULT 1,
    `start_date` DATE NULL,
    `end_date` DATE NULL,
    `target_audience` ENUM('all', 'residents', 'visitors', 'officials') DEFAULT 'all',
    `created_by` BIGINT UNSIGNED NOT NULL,
    `created_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    `updated_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    INDEX `idx_announcements_active` (`is_active`),
    INDEX `idx_announcements_type` (`type`),
    INDEX `idx_announcements_priority` (`priority`),
    INDEX `idx_announcements_dates` (`start_date`, `end_date`),
    INDEX `idx_announcements_homepage` (`show_on_homepage`),
    
    FOREIGN KEY (`created_by`) REFERENCES `users`(`id`) ON DELETE RESTRICT
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

### 📊 Village Data Table
```sql
CREATE TABLE `village_data` (
    `id` BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    `title` VARCHAR(255) NOT NULL,
    `value` VARCHAR(255) NOT NULL,
    `unit` VARCHAR(50) NULL,
    `description` TEXT NULL,
    `icon` VARCHAR(100) NULL,
    `color` VARCHAR(7) DEFAULT '#3B82F6',
    `type_id` BIGINT UNSIGNED NOT NULL,
    `sort_order` INT UNSIGNED DEFAULT 0,
    `is_active` TINYINT(1) DEFAULT 1,
    `show_on_homepage` TINYINT(1) DEFAULT 1,
    `last_updated` DATE NULL,
    `source` VARCHAR(255) NULL COMMENT 'data source',
    `created_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    `updated_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    INDEX `idx_village_data_type` (`type_id`),
    INDEX `idx_village_data_active` (`is_active`),
    INDEX `idx_village_data_homepage` (`show_on_homepage`),
    INDEX `idx_village_data_sort` (`sort_order`),
    
    FOREIGN KEY (`type_id`) REFERENCES `village_data_types`(`id`) ON DELETE RESTRICT
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

### 📈 Village Data Types Table
```sql
CREATE TABLE `village_data_types` (
    `id` BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    `name` VARCHAR(255) NOT NULL,
    `slug` VARCHAR(300) UNIQUE NOT NULL,
    `description` TEXT NULL,
    `icon` VARCHAR(100) NULL,
    `color` VARCHAR(7) DEFAULT '#3B82F6',
    `sort_order` INT UNSIGNED DEFAULT 0,
    `is_active` TINYINT(1) DEFAULT 1,
    `created_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    `updated_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    INDEX `idx_village_data_types_active` (`is_active`),
    INDEX `idx_village_data_types_sort` (`sort_order`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

### 📞 Contact Messages Table
```sql
CREATE TABLE `contact_messages` (
    `id` BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    `name` VARCHAR(255) NOT NULL,
    `email` VARCHAR(255) NOT NULL,
    `phone` VARCHAR(20) NULL,
    `subject` VARCHAR(255) NOT NULL,
    `message` TEXT NOT NULL,
    `status` ENUM('unread', 'read', 'replied', 'archived') DEFAULT 'unread',
    `priority` ENUM('low', 'medium', 'high') DEFAULT 'medium',
    `assigned_to` BIGINT UNSIGNED NULL,
    `replied_at` TIMESTAMP NULL,
    `reply_message` TEXT NULL,
    `ip_address` VARCHAR(45) NULL,
    `user_agent` TEXT NULL,
    `created_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    `updated_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    INDEX `idx_contact_status` (`status`),
    INDEX `idx_contact_priority` (`priority`),
    INDEX `idx_contact_assigned` (`assigned_to`),
    INDEX `idx_contact_created` (`created_at`),
    
    FOREIGN KEY (`assigned_to`) REFERENCES `users`(`id`) ON DELETE SET NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

### ⚙️ Settings Table
```sql
CREATE TABLE `settings` (
    `id` BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    `key` VARCHAR(255) UNIQUE NOT NULL,
    `value` LONGTEXT NULL,
    `type` ENUM('string', 'text', 'number', 'boolean', 'json', 'file') DEFAULT 'string',
    `group` VARCHAR(100) DEFAULT 'general',
    `description` TEXT NULL,
    `is_public` TINYINT(1) DEFAULT 0 COMMENT 'visible in frontend',
    `created_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    `updated_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    INDEX `idx_settings_group` (`group`),
    INDEX `idx_settings_public` (`is_public`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

## 🔐 Permission Tables (Spatie Laravel Permission)

### Roles Table
```sql
CREATE TABLE `roles` (
    `id` BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    `name` VARCHAR(255) NOT NULL,
    `guard_name` VARCHAR(255) NOT NULL,
    `description` TEXT NULL,
    `level` INT UNSIGNED DEFAULT 1 COMMENT 'hierarchy level',
    `created_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    `updated_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    UNIQUE KEY `roles_name_guard_name_unique` (`name`, `guard_name`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

### Permissions Table
```sql
CREATE TABLE `permissions` (
    `id` BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    `name` VARCHAR(255) NOT NULL,
    `guard_name` VARCHAR(255) NOT NULL,
    `description` TEXT NULL,
    `group` VARCHAR(100) NULL COMMENT 'permission group',
    `created_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    `updated_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    
    UNIQUE KEY `permissions_name_guard_name_unique` (`name`, `guard_name`),
    INDEX `idx_permissions_group` (`group`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

## 📋 Activity Log Table (Spatie Laravel Activitylog)

```sql
CREATE TABLE `activity_log` (
    `id` BIGINT UNSIGNED AUTO_INCREMENT PRIMARY KEY,
    `log_name` VARCHAR(255) NULL,
    `description` TEXT NOT NULL,
    `subject_type` VARCHAR(255) NULL,
    `event` VARCHAR(255) NULL,
    `subject_id` BIGINT UNSIGNED NULL,
    `causer_type` VARCHAR(255) NULL,
    `causer_id` BIGINT UNSIGNED NULL,
    `properties` JSON NULL,
    `batch_uuid` CHAR(36) NULL,
    `created_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    INDEX `subject` (`subject_type`, `subject_id`),
    INDEX `causer` (`causer_type`, `causer_id`),
    INDEX `activity_log_log_name_index` (`log_name`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_unicode_ci;
```

## 📊 Sample Data

### Default Roles
```sql
INSERT INTO `roles` (`name`, `guard_name`, `description`, `level`) VALUES
('Super Admin', 'web', 'Full system access', 4),
('Admin', 'web', 'Administrative access', 3),
('Editor', 'web', 'Content management access', 2),
('User', 'web', 'Basic user access', 1);
```

### Default Permissions
```sql
INSERT INTO `permissions` (`name`, `guard_name`, `description`, `group`) VALUES
-- Posts permissions
('posts.create', 'web', 'Create posts', 'posts'),
('posts.read', 'web', 'Read posts', 'posts'),
('posts.update', 'web', 'Update posts', 'posts'),
('posts.delete', 'web', 'Delete posts', 'posts'),
('posts.publish', 'web', 'Publish posts', 'posts'),

-- Users permissions
('users.create', 'web', 'Create users', 'users'),
('users.read', 'web', 'Read users', 'users'),
('users.update', 'web', 'Update users', 'users'),
('users.delete', 'web', 'Delete users', 'users'),

-- Settings permissions
('settings.read', 'web', 'Read settings', 'settings'),
('settings.update', 'web', 'Update settings', 'settings');
```

### Default Categories
```sql
INSERT INTO `categories` (`name`, `slug`, `type`, `color`, `icon`) VALUES
('Pengumuman', 'pengumuman', 'post', '#EF4444', 'megaphone'),
('Berita Desa', 'berita-desa', 'post', '#3B82F6', 'newspaper'),
('Kegiatan', 'kegiatan', 'post', '#10B981', 'calendar'),
('Pembangunan', 'pembangunan', 'post', '#F59E0B', 'building'),
('Galeri Kegiatan', 'galeri-kegiatan', 'gallery', '#8B5CF6', 'photo');
```

### Default Village Data Types
```sql
INSERT INTO `village_data_types` (`name`, `slug`, `icon`, `color`) VALUES
('Kependudukan', 'kependudukan', 'users', '#3B82F6'),
('Infrastruktur', 'infrastruktur', 'building', '#10B981'),
('Ekonomi', 'ekonomi', 'trending-up', '#F59E0B'),
('Pendidikan', 'pendidikan', 'academic-cap', '#8B5CF6'),
('Kesehatan', 'kesehatan', 'heart', '#EF4444'),
('Sosial', 'sosial', 'user-group', '#6B7280');
```

### Default Settings
```sql
INSERT INTO `settings` (`key`, `value`, `type`, `group`, `is_public`) VALUES
('site_name', 'Website Desa Karangrejo', 'string', 'general', 1),
('site_description', 'Website resmi Desa Karangrejo', 'text', 'general', 1),
('site_logo', '', 'file', 'general', 1),
('contact_email', 'info@karangrejo.desa.id', 'string', 'contact', 1),
('contact_phone', '021-12345678', 'string', 'contact', 1),
('contact_address', 'Jl. Desa No. 1, Karangrejo', 'text', 'contact', 1),
('social_facebook', '', 'string', 'social', 1),
('social_instagram', '', 'string', 'social', 1),
('social_youtube', '', 'string', 'social', 1),
('posts_per_page', '12', 'number', 'display', 0),
('gallery_per_page', '24', 'number', 'display', 0);
```

## 🔗 Relationships Summary

### One-to-Many Relationships
- `users` → `posts` (user_id)
- `users` → `pages` (user_id)
- `users` → `galleries` (uploaded_by)
- `users` → `announcements` (created_by)
- `categories` → `posts` (category_id)
- `categories` → `galleries` (category_id)
- `village_data_types` → `village_data` (type_id)

### Many-to-Many Relationships (through pivot tables)
- `users` ↔ `roles` (model_has_roles)
- `users` ↔ `permissions` (model_has_permissions)
- `roles` ↔ `permissions` (role_has_permissions)

### Self-Referencing Relationships
- `categories` → `categories` (parent_id untuk hierarchical categories)

## 📈 Performance Optimization

### Indexes Strategy
```sql
-- Composite indexes for common queries
CREATE INDEX `idx_posts_status_published` ON `posts`(`status`, `published_at`);
CREATE INDEX `idx_posts_category_status` ON `posts`(`category_id`, `status`);
CREATE INDEX `idx_posts_featured_published` ON `posts`(`is_featured`, `published_at`);

-- Full-text search indexes
CREATE FULLTEXT INDEX `idx_posts_fulltext` ON `posts`(`title`, `content`, `excerpt`);
CREATE FULLTEXT INDEX `idx_pages_fulltext` ON `pages`(`title`, `content`);
```

### Storage Optimization
- **Images**: Stored in `storage/app/public/` dengan auto-generated thumbnails
- **Backups**: Automated daily backups menggunakan Spatie Laravel Backup
- **Logs**: Rotated daily, kept for 30 days
- **Cache**: Redis untuk session dan application cache

---
**Database schema dirancang untuk performa optimal dan skalabilitas** 🗄️
