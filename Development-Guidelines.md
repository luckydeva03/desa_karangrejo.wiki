# 💻 Development Guidelines

Panduan development untuk Website Desa Karangrejo agar konsisten dan berkualitas tinggi.

## 🎯 Overview

Guidelines ini memastikan semua developer mengikuti standar yang sama dalam coding, dokumentasi, dan workflow development untuk menjaga kualitas dan maintainability aplikasi.

## 📋 Prerequisites

### Minimal Requirements
- **PHP**: 8.2+
- **Composer**: 2.5+
- **Node.js**: 18.0+
- **NPM/Yarn**: Latest stable
- **MySQL**: 8.0+
- **Git**: 2.35+

### Recommended Tools
- **IDE**: VSCode, PhpStorm, atau Sublime Text
- **Database Manager**: phpMyAdmin, Sequel Pro, atau DBeaver
- **API Testing**: Postman atau Insomnia
- **Git Client**: Sourcetree, GitKraken, atau terminal

## 🏗️ Coding Standards

### PHP Standards (PSR-12)

#### Class Structure
```php
<?php

declare(strict_types=1);

namespace App\Http\Controllers\Frontend;

use App\Http\Controllers\Controller;
use App\Http\Requests\PostRequest;
use App\Models\Post;
use App\Models\Category;
use Illuminate\Http\Request;
use Illuminate\View\View;
use Illuminate\Http\RedirectResponse;

/**
 * Post Controller untuk frontend website
 * 
 * Handle semua operasi yang berkaitan dengan posts
 * di bagian frontend (public website)
 */
class PostController extends Controller
{
    /**
     * Display a listing of posts
     */
    public function index(Request $request): View
    {
        $posts = Post::published()
            ->with(['category', 'user'])
            ->when($request->get('category'), function ($query, $category) {
                return $query->whereHas('category', function ($q) use ($category) {
                    $q->where('slug', $category);
                });
            })
            ->when($request->get('search'), function ($query, $search) {
                return $query->where('title', 'like', "%{$search}%")
                    ->orWhere('content', 'like', "%{$search}%");
            })
            ->latest('published_at')
            ->paginate(12);

        $categories = Category::active()
            ->where('type', 'post')
            ->withCount('posts')
            ->orderBy('name')
            ->get();

        return view('frontend.posts.index', compact('posts', 'categories'));
    }

    /**
     * Display the specified post
     */
    public function show(Post $post): View
    {
        // Increment view count
        $post->increment('views');

        // Get related posts
        $relatedPosts = Post::published()
            ->where('category_id', $post->category_id)
            ->where('id', '!=', $post->id)
            ->limit(3)
            ->get();

        return view('frontend.posts.show', compact('post', 'relatedPosts'));
    }
}
```

#### Model Best Practices
```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;
use Illuminate\Database\Eloquent\Relations\HasMany;
use Illuminate\Database\Eloquent\SoftDeletes;
use Spatie\Activitylog\Traits\LogsActivity;
use Spatie\Activitylog\LogOptions;

/**
 * Post Model
 * 
 * @property int $id
 * @property string $title
 * @property string $slug
 * @property string $content
 * @property string $status
 * @property int $category_id
 * @property int $user_id
 * @property \Carbon\Carbon $published_at
 * @property \Carbon\Carbon $created_at
 * @property \Carbon\Carbon $updated_at
 */
class Post extends Model
{
    use HasFactory, LogsActivity;

    /**
     * The attributes that are mass assignable.
     */
    protected $fillable = [
        'title',
        'slug',
        'excerpt',
        'content',
        'featured_image',
        'status',
        'meta_description',
        'meta_keywords',
        'is_featured',
        'published_at',
        'category_id',
        'user_id',
    ];

    /**
     * The attributes that should be cast.
     */
    protected $casts = [
        'published_at' => 'datetime',
        'is_featured' => 'boolean',
        'views' => 'integer',
    ];

    /**
     * Activity log options
     */
    public function getActivitylogOptions(): LogOptions
    {
        return LogOptions::defaults()
            ->logOnly(['title', 'status', 'published_at'])
            ->logOnlyDirty()
            ->dontSubmitEmptyLogs();
    }

    // Relationships
    public function category(): BelongsTo
    {
        return $this->belongsTo(Category::class);
    }

    public function user(): BelongsTo
    {
        return $this->belongsTo(User::class);
    }

    // Scopes
    public function scopePublished($query)
    {
        return $query->where('status', 'published')
            ->whereNotNull('published_at')
            ->where('published_at', '<=', now());
    }

    public function scopeFeatured($query)
    {
        return $query->where('is_featured', true);
    }

    // Accessors & Mutators
    public function getReadingTimeAttribute(): string
    {
        $wordCount = str_word_count(strip_tags($this->content));
        $minutes = ceil($wordCount / 200); // Average reading speed
        
        return $minutes . ' menit';
    }

    public function getExcerptAttribute($value): string
    {
        if (!empty($value)) {
            return $value;
        }

        return \Str::limit(strip_tags($this->content), 160);
    }
}
```

### Frontend Standards

#### Blade Templates
```blade
{{-- resources/views/frontend/posts/index.blade.php --}}
@extends('layouts.frontend')

@section('title', 'Berita Desa - ' . config('app.name'))
@section('meta_description', 'Berita terbaru dari Desa Karangrejo')

@section('content')
<div class="container mx-auto px-4 py-8">
    {{-- Page Header --}}
    <div class="mb-8">
        <h1 class="text-3xl md:text-4xl font-bold text-gray-800 mb-4">
            Berita Desa
        </h1>
        <p class="text-gray-600 text-lg">
            Informasi terkini seputar kegiatan dan perkembangan Desa Karangrejo
        </p>
    </div>

    {{-- Search & Filter --}}
    <div class="mb-8">
        <form method="GET" class="flex flex-col md:flex-row gap-4">
            <div class="flex-1">
                <input 
                    type="text" 
                    name="search" 
                    value="{{ request('search') }}"
                    placeholder="Cari berita..."
                    class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500"
                >
            </div>
            <div class="md:w-48">
                <select 
                    name="category" 
                    class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-blue-500"
                >
                    <option value="">Semua Kategori</option>
                    @foreach($categories as $category)
                        <option 
                            value="{{ $category->slug }}" 
                            {{ request('category') === $category->slug ? 'selected' : '' }}
                        >
                            {{ $category->name }}
                        </option>
                    @endforeach
                </select>
            </div>
            <button 
                type="submit"
                class="px-6 py-2 bg-blue-600 text-white rounded-lg hover:bg-blue-700 transition-colors"
            >
                Cari
            </button>
        </form>
    </div>

    {{-- Posts Grid --}}
    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6 mb-8">
        @forelse($posts as $post)
            <x-post-card :post="$post" />
        @empty
            <div class="col-span-full text-center py-12">
                <div class="text-gray-400 text-6xl mb-4">📰</div>
                <h3 class="text-xl font-semibold text-gray-600 mb-2">
                    Belum Ada Berita
                </h3>
                <p class="text-gray-500">
                    Berita akan ditampilkan di sini setelah dipublikasikan.
                </p>
            </div>
        @endforelse
    </div>

    {{-- Pagination --}}
    {{ $posts->appends(request()->query())->links() }}
</div>
@endsection

@push('scripts')
<script>
    // Auto-submit form when category changes
    document.querySelector('select[name="category"]').addEventListener('change', function() {
        this.form.submit();
    });
</script>
@endpush
```

#### CSS/Tailwind Standards
```css
/* resources/css/app.css */

/* Base Components */
@layer components {
    /* Buttons */
    .btn {
        @apply inline-flex items-center justify-center px-4 py-2 border border-transparent text-sm font-medium rounded-md transition-all duration-200 focus:outline-none focus:ring-2 focus:ring-offset-2;
    }
    
    .btn-primary {
        @apply btn bg-blue-600 text-white hover:bg-blue-700 focus:ring-blue-500;
    }
    
    .btn-secondary {
        @apply btn bg-gray-200 text-gray-900 hover:bg-gray-300 focus:ring-gray-500;
    }
    
    .btn-danger {
        @apply btn bg-red-600 text-white hover:bg-red-700 focus:ring-red-500;
    }

    /* Form Inputs */
    .form-input {
        @apply block w-full px-3 py-2 border border-gray-300 rounded-md shadow-sm placeholder-gray-400 focus:outline-none focus:ring-blue-500 focus:border-blue-500 sm:text-sm;
    }
    
    .form-label {
        @apply block text-sm font-medium text-gray-700 mb-1;
    }
    
    .form-error {
        @apply mt-1 text-sm text-red-600;
    }

    /* Cards */
    .card {
        @apply bg-white rounded-lg shadow-md border border-gray-200 overflow-hidden;
    }
    
    .card-header {
        @apply px-6 py-4 border-b border-gray-200 bg-gray-50;
    }
    
    .card-body {
        @apply px-6 py-4;
    }
}

/* Utilities */
@layer utilities {
    .text-balance {
        text-wrap: balance;
    }
    
    .scrollbar-hide {
        -ms-overflow-style: none;
        scrollbar-width: none;
    }
    
    .scrollbar-hide::-webkit-scrollbar {
        display: none;
    }
}
```

#### JavaScript Standards
```javascript
// resources/js/app.js

import './bootstrap';
import Alpine from 'alpinejs';

// Alpine.js Global Components
document.addEventListener('alpine:init', () => {
    // Dropdown Component
    Alpine.data('dropdown', () => ({
        open: false,
        
        toggle() {
            this.open = !this.open;
        },
        
        close() {
            this.open = false;
        }
    }));
    
    // Modal Component
    Alpine.data('modal', () => ({
        open: false,
        
        show() {
            this.open = true;
            document.body.style.overflow = 'hidden';
        },
        
        hide() {
            this.open = false;
            document.body.style.overflow = 'auto';
        }
    }));
    
    // Image Gallery Component
    Alpine.data('gallery', () => ({
        currentIndex: 0,
        images: [],
        
        init() {
            this.images = Array.from(this.$el.querySelectorAll('img')).map(img => ({
                src: img.src,
                alt: img.alt
            }));
        },
        
        next() {
            this.currentIndex = (this.currentIndex + 1) % this.images.length;
        },
        
        prev() {
            this.currentIndex = this.currentIndex === 0 ? this.images.length - 1 : this.currentIndex - 1;
        }
    }));
});

// Global Functions
window.Alpine = Alpine;
Alpine.start();

// Utilities
window.showToast = function(message, type = 'info') {
    // Custom toast notification
    const toast = document.createElement('div');
    toast.className = `fixed top-4 right-4 px-6 py-3 rounded-lg text-white z-50 ${
        type === 'success' ? 'bg-green-500' :
        type === 'error' ? 'bg-red-500' :
        type === 'warning' ? 'bg-yellow-500' : 'bg-blue-500'
    }`;
    toast.textContent = message;
    
    document.body.appendChild(toast);
    
    setTimeout(() => {
        toast.remove();
    }, 3000);
};

// Form Validation Helper
window.validateForm = function(form) {
    const inputs = form.querySelectorAll('[required]');
    let isValid = true;
    
    inputs.forEach(input => {
        if (!input.value.trim()) {
            input.classList.add('border-red-500');
            isValid = false;
        } else {
            input.classList.remove('border-red-500');
        }
    });
    
    return isValid;
};
```

## 🔄 Git Workflow

### Branch Strategy
```bash
main                 # Production branch
├── develop          # Development branch
├── feature/posts    # Feature branches
├── feature/gallery  # Feature branches
├── hotfix/security  # Hotfix branches
└── release/v1.2.0   # Release branches
```

### Commit Message Format
```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation
- `style`: Code style changes
- `refactor`: Code refactoring
- `test`: Adding tests
- `chore`: Maintenance tasks

**Examples:**
```bash
feat(posts): add featured posts functionality

- Add is_featured column to posts table
- Create featured posts scope
- Update frontend to display featured posts
- Add admin toggle for featured status

Closes #123

fix(auth): resolve login redirect issue

The login redirect was not working properly for admin users.
Fixed by updating the RedirectIfAuthenticated middleware.

Fixes #456

docs(api): update API documentation

- Add new endpoints documentation
- Fix response examples
- Update authentication section

chore(deps): update Laravel to 12.1.0

- Update composer dependencies
- Fix deprecated method calls
- Update config files
```

### Pre-commit Checks
```bash
# Install pre-commit hooks
composer install
npm install
php artisan migrate --seed

# Run tests
php artisan test
npm run test

# Code quality checks
vendor/bin/phpstan analyse
vendor/bin/pint --test
npm run lint
```

## 🧪 Testing Standards

### Unit Tests
```php
<?php

namespace Tests\Unit\Models;

use App\Models\Post;
use App\Models\User;
use App\Models\Category;
use Tests\TestCase;
use Illuminate\Foundation\Testing\RefreshDatabase;

class PostTest extends TestCase
{
    use RefreshDatabase;

    public function test_post_belongs_to_user(): void
    {
        $user = User::factory()->create();
        $post = Post::factory()->create(['user_id' => $user->id]);

        $this->assertInstanceOf(User::class, $post->user);
        $this->assertEquals($user->id, $post->user->id);
    }

    public function test_post_belongs_to_category(): void
    {
        $category = Category::factory()->create();
        $post = Post::factory()->create(['category_id' => $category->id]);

        $this->assertInstanceOf(Category::class, $post->category);
        $this->assertEquals($category->id, $post->category->id);
    }

    public function test_published_scope_returns_only_published_posts(): void
    {
        Post::factory()->create(['status' => 'published', 'published_at' => now()->subDay()]);
        Post::factory()->create(['status' => 'draft']);
        Post::factory()->create(['status' => 'published', 'published_at' => now()->addDay()]);

        $publishedPosts = Post::published()->get();

        $this->assertCount(1, $publishedPosts);
        $this->assertEquals('published', $publishedPosts->first()->status);
    }

    public function test_reading_time_accessor(): void
    {
        $content = str_repeat('word ', 200); // 200 words = ~1 minute
        $post = Post::factory()->create(['content' => $content]);

        $this->assertEquals('1 menit', $post->reading_time);
    }
}
```

### Feature Tests
```php
<?php

namespace Tests\Feature\Frontend;

use App\Models\Post;
use App\Models\Category;
use Tests\TestCase;
use Illuminate\Foundation\Testing\RefreshDatabase;

class PostControllerTest extends TestCase
{
    use RefreshDatabase;

    public function test_can_view_posts_index(): void
    {
        $category = Category::factory()->create();
        Post::factory(3)->create([
            'status' => 'published',
            'published_at' => now()->subDay(),
            'category_id' => $category->id
        ]);

        $response = $this->get('/berita');

        $response->assertStatus(200);
        $response->assertViewIs('frontend.posts.index');
        $response->assertViewHas('posts');
        $response->assertSee('Berita Desa');
    }

    public function test_can_view_single_post(): void
    {
        $post = Post::factory()->create([
            'status' => 'published',
            'published_at' => now()->subDay()
        ]);

        $response = $this->get("/berita/{$post->slug}");

        $response->assertStatus(200);
        $response->assertViewIs('frontend.posts.show');
        $response->assertViewHas('post');
        $response->assertSee($post->title);
    }

    public function test_post_view_count_increments(): void
    {
        $post = Post::factory()->create([
            'status' => 'published',
            'published_at' => now()->subDay(),
            'views' => 0
        ]);

        $this->get("/berita/{$post->slug}");

        $this->assertEquals(1, $post->fresh()->views);
    }

    public function test_can_search_posts(): void
    {
        $post1 = Post::factory()->create([
            'title' => 'Laravel Tutorial',
            'status' => 'published',
            'published_at' => now()->subDay()
        ]);

        $post2 = Post::factory()->create([
            'title' => 'Vue.js Guide',
            'status' => 'published',
            'published_at' => now()->subDay()
        ]);

        $response = $this->get('/berita?search=Laravel');

        $response->assertStatus(200);
        $response->assertSee($post1->title);
        $response->assertDontSee($post2->title);
    }
}
```

## 📊 Performance Guidelines

### Database Optimization
```php
// ✅ Good - Eager loading
$posts = Post::with(['category', 'user'])->published()->get();

// ❌ Bad - N+1 queries
$posts = Post::published()->get();
foreach ($posts as $post) {
    echo $post->category->name; // N+1 query
}

// ✅ Good - Chunking for large datasets
Post::chunk(100, function ($posts) {
    foreach ($posts as $post) {
        // Process post
    }
});

// ✅ Good - Using indexes
Post::where('status', 'published')
    ->where('published_at', '<=', now())
    ->orderBy('published_at', 'desc')
    ->get();
```

### Caching Strategy
```php
// Model caching
public function getPopularPosts()
{
    return Cache::remember('popular_posts', 3600, function () {
        return Post::published()
            ->orderBy('views', 'desc')
            ->limit(5)
            ->get();
    });
}

// View caching
public function index()
{
    $cacheKey = 'posts_page_' . request('page', 1);
    
    $data = Cache::remember($cacheKey, 1800, function () {
        return [
            'posts' => Post::published()->paginate(12),
            'categories' => Category::active()->get()
        ];
    });
    
    return view('frontend.posts.index', $data);
}
```

## 📚 Documentation Standards

### Code Documentation
```php
/**
 * Create a new post
 *
 * @param  PostRequest  $request  The validated request data
 * @return RedirectResponse
 * 
 * @throws \Exception When post creation fails
 */
public function store(PostRequest $request): RedirectResponse
{
    try {
        $post = Post::create($request->validated());
        
        return redirect()
            ->route('admin.posts.index')
            ->with('success', 'Post berhasil dibuat.');
    } catch (\Exception $e) {
        return redirect()
            ->back()
            ->withInput()
            ->with('error', 'Gagal membuat post: ' . $e->getMessage());
    }
}
```

### API Documentation
```php
/**
 * @api {get} /api/v1/posts Get Posts
 * @apiName GetPosts
 * @apiGroup Posts
 * @apiVersion 1.0.0
 *
 * @apiParam {Number} [page=1] Page number
 * @apiParam {Number} [per_page=12] Items per page
 * @apiParam {String} [search] Search query
 * @apiParam {Number} [category] Category ID
 *
 * @apiSuccess {Boolean} success Response status
 * @apiSuccess {Object[]} data Posts array
 * @apiSuccess {Number} data.id Post ID
 * @apiSuccess {String} data.title Post title
 * @apiSuccess {String} data.excerpt Post excerpt
 * 
 * @apiSuccessExample {json} Success Response:
 * {
 *   "success": true,
 *   "data": [
 *     {
 *       "id": 1,
 *       "title": "Example Post",
 *       "excerpt": "This is an example post"
 *     }
 *   ]
 * }
 */
```

## 🔒 Security Guidelines

### Input Validation
```php
// Form Request
class PostRequest extends FormRequest
{
    public function rules(): array
    {
        return [
            'title' => ['required', 'string', 'max:255'],
            'content' => ['required', 'string'],
            'category_id' => ['required', 'exists:categories,id'],
            'featured_image' => ['nullable', 'image', 'max:2048'], // 2MB max
            'status' => ['required', 'in:draft,published'],
        ];
    }
    
    public function messages(): array
    {
        return [
            'title.required' => 'Judul harus diisi.',
            'content.required' => 'Konten harus diisi.',
            'category_id.exists' => 'Kategori tidak valid.',
        ];
    }
}

// Controller
public function store(PostRequest $request)
{
    // Data sudah tervalidasi otomatis
    $post = Post::create($request->validated());
    
    return redirect()->route('posts.index');
}
```

### File Upload Security
```php
public function uploadImage(Request $request)
{
    $request->validate([
        'image' => [
            'required',
            'image',
            'mimes:jpeg,png,jpg,webp',
            'max:2048',
            'dimensions:max_width=2000,max_height=2000'
        ]
    ]);
    
    $file = $request->file('image');
    
    // Generate unique filename
    $filename = Str::random(40) . '.' . $file->getClientOriginalExtension();
    
    // Store in secure location
    $path = $file->storeAs('posts', $filename, 'public');
    
    return response()->json(['path' => $path]);
}
```

---
**Guidelines ini memastikan kode berkualitas tinggi dan maintainable** 💻
