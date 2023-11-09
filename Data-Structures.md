# Experience Type
```json
{
  "sys": {
    "space": {
      "sys": {
        "type": "Link",
        "linkType": "Space",
        "id": "kvosm7xpiri7"
      }
    },
    "id": "experienceType",
    "type": "ContentType",
    "createdAt": "2023-11-09T14:08:03.895Z",
    "updatedAt": "2023-11-09T14:08:04.323Z",
    "environment": {
      "sys": {
        "id": "experience-builder-map",
        "type": "Link",
        "linkType": "Environment"
      }
    },
    "publishedVersion": 1,
    "publishedAt": "2023-11-09T14:08:04.323Z",
    "firstPublishedAt": "2023-11-09T14:08:04.323Z",
    "createdBy": {
      "sys": {
        "type": "Link",
        "linkType": "User",
        "id": "1Y6Gnntz7WGKHwYuP97eko"
      }
    },
    "updatedBy": {
      "sys": {
        "type": "Link",
        "linkType": "User",
        "id": "1Y6Gnntz7WGKHwYuP97eko"
      }
    },
    "publishedCounter": 1,
    "version": 2,
    "publishedBy": {
      "sys": {
        "type": "Link",
        "linkType": "User",
        "id": "1Y6Gnntz7WGKHwYuP97eko"
      }
    }
  },
  "displayField": "title",
  "name": "Experience Type",
  "description": "",
  "fields": [
    {
      "id": "title",
      "apiName": "title",
      "name": "Title",
      "type": "Symbol",
      "localized": false,
      "required": true,
      "validations": [],
      "disabled": false,
      "omitted": false
    },
    {
      "id": "slug",
      "apiName": "slug",
      "name": "Slug",
      "type": "Symbol",
      "localized": false,
      "required": true,
      "validations": [
        {
          "unique": true
        }
      ],
      "disabled": false,
      "omitted": false
    },
    {
      "id": "componentTree",
      "apiName": "componentTree",
      "name": "Component Tree",
      "type": "Object",
      "localized": false,
      "required": true,
      "validations": [],
      "disabled": false,
      "omitted": false
    },
    {
      "id": "dataSource",
      "apiName": "dataSource",
      "name": "Data Source",
      "type": "Object",
      "localized": false,
      "required": true,
      "validations": [],
      "disabled": false,
      "omitted": false
    },
    {
      "id": "unboundValues",
      "apiName": "unboundValues",
      "name": "Unbound Values",
      "type": "Object",
      "localized": false,
      "required": true,
      "validations": [],
      "disabled": false,
      "omitted": false
    },
    {
      "id": "componentSettings",
      "apiName": "componentSettings",
      "name": "Component Settings",
      "type": "Object",
      "localized": false,
      "required": false,
      "validations": [],
      "disabled": false,
      "omitted": false
    },
    {
      "id": "usedComponents",
      "apiName": "usedComponents",
      "name": "Used Components",
      "type": "Array",
      "localized": false,
      "required": false,
      "validations": [],
      "disabled": false,
      "omitted": false,
      "items": {
        "type": "Link",
        "validations": [
          {
            "linkContentType": ["experienceType"]
          }
        ],
        "linkType": "Entry"
      }
    }
  ],
  "metadata": {
    "annotations": {
      "ContentTypeField": {
        "dataSource": [
          {
            "sys": {
              "id": "Contentful:ExperienceBuilderField",
              "type": "Link",
              "linkType": "Annotation"
            },
            "parameters": {
              "purpose": "dataSource"
            }
          }
        ],
        "componentTree": [
          {
            "sys": {
              "id": "Contentful:ExperienceBuilderField",
              "type": "Link",
              "linkType": "Annotation"
            },
            "parameters": {
              "purpose": "componentTree"
            }
          }
        ],
        "unboundValues": [
          {
            "sys": {
              "id": "Contentful:ExperienceBuilderField",
              "type": "Link",
              "linkType": "Annotation"
            },
            "parameters": {
              "purpose": "unboundValues"
            }
          }
        ],
        "usedComponents": [
          {
            "sys": {
              "id": "Contentful:ExperienceBuilderField",
              "type": "Link",
              "linkType": "Annotation"
            },
            "parameters": {
              "purpose": "usedComponents"
            }
          }
        ],
        "componentSettings": [
          {
            "sys": {
              "id": "Contentful:ExperienceBuilderField",
              "type": "Link",
              "linkType": "Annotation"
            },
            "parameters": {
              "purpose": "componentSettings"
            }
          }
        ]
      }
    }
  }
}
```json