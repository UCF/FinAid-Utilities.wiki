## Navigation
- [Plugin Extensions and Overrides](#plugin-extensions-and-overrides)
- [Other Functionality](#other-functionality)

-----

## Plugin Extensions and Overrides

The FinAid Utilities plugin provides built-in compatibility for the plugins listed below.  The extensions or overrides provided by this plugin are also noted:

### [UCF Post List Shortcode](https://github.com/UCF/UCF-Post-List-Shortcode)
#### Grouped post list layout
Adds a new layout, `grouped`, along with a unique set of shortcode attributes that allow you to generate a list of posts grouped by subterms of a given taxonomy term.  This functionality is particularly useful for displaying grouped lists of downloadable forms ([Documents](https://github.com/UCF/UCF-Document-Plugin)).

##### New Attributes:
| _Option_ | _Description_ | _Default_ |
| -------- | ------------- | --------- |
| `group_by_subterm` | (Boolean) Specify whether results should be grouped by subterms. | `false` |
| `group_by_subterm_tax` | The taxonomy of the term whose subterms should be used for grouping. | "grouped" |
| `group_by_subterm_term` | The term whose subterms should be used for grouping. | |

##### Examples:
- Display all Documents under the "2019-2020 Forms" Directory, grouped by all "2019-2020 Forms" subterms.

  `[ucf-post-list layout="grouped" post_type="document" tax_directory="2019-2020-forms" tax_directory__field="slug" posts_per_page="-1" group_by_subterm="true" group_by_subterm_tax="directory" group_by_subterm_term="2019-2020-forms"]`

  See the [UCF Post List Shortcode README](https://github.com/UCF/UCF-Post-List-Shortcode#usage) for more information about other shortcode attributes used in this example.
  

-----

## Other Functionality

### Taxonomy Archive Redirects
Because the Financial Aid website doesn't utilize WordPress's built-in archives for categories and tags, this plugin automatically redirects all requests for these archives to the site homepage.