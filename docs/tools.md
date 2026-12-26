# Hugo MCP 工具合同

本文件由 `scripts/generate_tools_docs.py` 从 `server.py` 的 `TOOLS` 注册表生成。
实际工具列表、参数 Schema 与本文保持一致；当前服务提供 20 个工具。

## `hugo_list_posts`

List Hugo posts and their revisions. Supports flat Markdown and Page Bundles.

### 输入 Schema

```json
{
  "type": "object",
  "properties": {
    "status": {
      "type": "string",
      "enum": [
        "all",
        "draft",
        "publish"
      ]
    },
    "query": {
      "type": "string"
    },
    "limit": {
      "type": "integer"
    },
    "offset": {
      "type": "integer"
    }
  }
}
```

## `hugo_get_post`

Read one Hugo post, including Page Bundle media metadata when available.

### 输入 Schema

```json
{
  "type": "object",
  "required": [
    "slug"
  ],
  "properties": {
    "slug": {
      "type": "string"
    }
  }
}
```

## `hugo_create_draft`

Create a draft post. New drafts use a Hugo Page Bundle by default. Requires request_id.

### 输入 Schema

```json
{
  "type": "object",
  "required": [
    "title",
    "request_id"
  ],
  "properties": {
    "title": {
      "type": "string"
    },
    "slug": {
      "type": "string",
      "pattern": "^[a-z0-9][a-z0-9-]{0,120}$"
    },
    "content": {
      "type": "string"
    },
    "categories": {
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "tags": {
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "bundle": {
      "type": "boolean",
      "default": true
    },
    "request_id": {
      "type": "string"
    }
  }
}
```

## `hugo_update_draft`

Edit a draft only. For a published post use hugo_create_revision.

### 输入 Schema

```json
{
  "type": "object",
  "required": [
    "slug",
    "expected_revision",
    "request_id"
  ],
  "properties": {
    "slug": {
      "type": "string"
    },
    "expected_revision": {
      "type": "string"
    },
    "request_id": {
      "type": "string"
    },
    "title": {
      "type": "string",
      "minLength": 1,
      "maxLength": 200
    },
    "content": {
      "type": "string"
    },
    "categories": {
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "tags": {
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "summary": {
      "type": "string"
    },
    "date": {
      "type": "string"
    }
  },
  "additionalProperties": false
}
```

## `hugo_create_revision`

Create a private edit of a published post, optionally from its own snapshot. The request_id is the revision_id.

### 输入 Schema

```json
{
  "type": "object",
  "required": [
    "slug",
    "expected_revision",
    "request_id"
  ],
  "properties": {
    "slug": {
      "type": "string"
    },
    "expected_revision": {
      "type": "string"
    },
    "request_id": {
      "type": "string"
    },
    "title": {
      "type": "string",
      "minLength": 1,
      "maxLength": 200
    },
    "content": {
      "type": "string"
    },
    "categories": {
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "tags": {
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "summary": {
      "type": "string"
    },
    "date": {
      "type": "string"
    },
    "restore_from": {
      "type": "string",
      "pattern": "^snapshot-[0-9a-f]{64}$"
    }
  },
  "additionalProperties": false
}
```

## `hugo_list_revisions`

List private edit and snapshot metadata for an existing post.

### 输入 Schema

```json
{
  "type": "object",
  "required": [
    "slug"
  ],
  "properties": {
    "slug": {
      "type": "string"
    },
    "limit": {
      "type": "integer"
    },
    "offset": {
      "type": "integer"
    }
  }
}
```

## `hugo_get_revision`

Read a private edit or snapshot with both hashes and check if the source has changed.

### 输入 Schema

```json
{
  "type": "object",
  "required": [
    "slug",
    "revision_id"
  ],
  "properties": {
    "slug": {
      "type": "string"
    },
    "revision_id": {
      "type": "string"
    }
  },
  "additionalProperties": false
}
```

## `hugo_update_revision`

Edit a private revision, checking both source and edit hashes. Does not build.

### 输入 Schema

```json
{
  "type": "object",
  "required": [
    "slug",
    "expected_revision",
    "request_id",
    "revision_id",
    "expected_edit_revision"
  ],
  "properties": {
    "slug": {
      "type": "string"
    },
    "expected_revision": {
      "type": "string"
    },
    "request_id": {
      "type": "string"
    },
    "revision_id": {
      "type": "string"
    },
    "expected_edit_revision": {
      "type": "string"
    },
    "title": {
      "type": "string",
      "minLength": 1,
      "maxLength": 200
    },
    "content": {
      "type": "string"
    },
    "categories": {
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "tags": {
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "summary": {
      "type": "string"
    },
    "date": {
      "type": "string"
    }
  },
  "additionalProperties": false
}
```

## `hugo_publish_revision`

Apply the approved edit to its unchanged published source and build.

### 输入 Schema

```json
{
  "type": "object",
  "required": [
    "slug",
    "expected_revision",
    "request_id",
    "revision_id",
    "expected_edit_revision"
  ],
  "properties": {
    "slug": {
      "type": "string"
    },
    "expected_revision": {
      "type": "string"
    },
    "request_id": {
      "type": "string"
    },
    "revision_id": {
      "type": "string"
    },
    "expected_edit_revision": {
      "type": "string"
    }
  },
  "additionalProperties": false
}
```

## `hugo_get_operation`

Read the state and phase of a mutation without exposing private payloads.

### 输入 Schema

```json
{
  "type": "object",
  "required": [
    "request_id"
  ],
  "properties": {
    "request_id": {
      "type": "string"
    }
  },
  "additionalProperties": false
}
```

## `hugo_list_pending_operations`

List pending operations. Resume by replaying the original tool, parameters and request_id.

### 输入 Schema

```json
{
  "type": "object",
  "required": [],
  "properties": {},
  "additionalProperties": false
}
```

## `hugo_publish_post`

Publish a draft, rebuild Hugo, and return the new revision. Cannot publish private edits.

### 输入 Schema

```json
{
  "type": "object",
  "required": [
    "slug",
    "expected_revision",
    "request_id"
  ],
  "properties": {
    "slug": {
      "type": "string"
    },
    "expected_revision": {
      "type": "string"
    },
    "request_id": {
      "type": "string"
    }
  }
}
```

## `hugo_unpublish_post`

Move a published post back to draft and rebuild Hugo.

### 输入 Schema

```json
{
  "type": "object",
  "required": [
    "slug",
    "expected_revision",
    "request_id"
  ],
  "properties": {
    "slug": {
      "type": "string"
    },
    "expected_revision": {
      "type": "string"
    },
    "request_id": {
      "type": "string"
    }
  }
}
```

## `hugo_delete_post`

Soft-delete a post or Page Bundle into the private Hugo MCP trash and rebuild Hugo.

### 输入 Schema

```json
{
  "type": "object",
  "required": [
    "slug",
    "expected_revision",
    "request_id"
  ],
  "properties": {
    "slug": {
      "type": "string"
    },
    "expected_revision": {
      "type": "string"
    },
    "request_id": {
      "type": "string"
    }
  }
}
```

## `hugo_migrate_post_bundle`

Move one legacy flat post into content/posts/<slug>/index.md without changing its slug.

### 输入 Schema

```json
{
  "type": "object",
  "required": [
    "slug",
    "expected_revision",
    "request_id"
  ],
  "properties": {
    "slug": {
      "type": "string"
    },
    "expected_revision": {
      "type": "string"
    },
    "request_id": {
      "type": "string"
    }
  }
}
```

## `hugo_upload_media`

Upload a validated image into a Page Bundle and return a relative Markdown reference.

### 输入 Schema

```json
{
  "type": "object",
  "required": [
    "post_slug",
    "mime_type",
    "data_base64",
    "request_id"
  ],
  "properties": {
    "post_slug": {
      "type": "string"
    },
    "filename": {
      "type": "string"
    },
    "mime_type": {
      "type": "string",
      "enum": [
        "image/jpeg",
        "image/png",
        "image/webp",
        "image/gif"
      ]
    },
    "data_base64": {
      "type": "string"
    },
    "alt": {
      "type": "string",
      "maxLength": 300
    },
    "role": {
      "type": "string",
      "enum": [
        "cover",
        "inline",
        "attachment"
      ],
      "default": "inline"
    },
    "request_id": {
      "type": "string"
    }
  }
}
```

## `hugo_list_media`

List image media stored beside a Page Bundle index.md.

### 输入 Schema

```json
{
  "type": "object",
  "required": [
    "post_slug"
  ],
  "properties": {
    "post_slug": {
      "type": "string"
    }
  }
}
```

## `hugo_delete_media`

Soft-delete one Page Bundle media file after checking its media revision, then rebuild Hugo.

### 输入 Schema

```json
{
  "type": "object",
  "required": [
    "post_slug",
    "filename",
    "expected_revision",
    "request_id"
  ],
  "properties": {
    "post_slug": {
      "type": "string"
    },
    "filename": {
      "type": "string"
    },
    "expected_revision": {
      "type": "string"
    },
    "request_id": {
      "type": "string"
    }
  }
}
```

## `hugo_batch_posts`

Preview (default) or execute up to 50 explicit publish, unpublish, or soft-delete operations. Validate every revision before any write, then build once after output tracking is initialized. Execution requires request_id; retry identical inputs to resume pending work.

### 输入 Schema

```json
{
  "type": "object",
  "required": [
    "items"
  ],
  "properties": {
    "items": {
      "type": "array",
      "minItems": 1,
      "maxItems": 50,
      "items": {
        "type": "object",
        "required": [
          "action",
          "slug",
          "expected_revision"
        ],
        "additionalProperties": false,
        "properties": {
          "action": {
            "type": "string",
            "enum": [
              "publish",
              "unpublish",
              "delete"
            ]
          },
          "slug": {
            "type": "string"
          },
          "expected_revision": {
            "type": "string"
          }
        }
      }
    },
    "dry_run": {
      "type": "boolean",
      "default": true
    },
    "request_id": {
      "type": "string"
    }
  },
  "allOf": [
    {
      "if": {
        "required": [
          "dry_run"
        ],
        "properties": {
          "dry_run": {
            "const": false
          }
        }
      },
      "then": {
        "required": [
          "request_id"
        ]
      }
    }
  ]
}
```

## `hugo_build`

Build the Hugo site from the current Markdown source and Page Bundles.

### 输入 Schema

```json
{
  "type": "object",
  "properties": {}
}
```
