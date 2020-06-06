```c
struct JSON { void* dummy };
```
This is a utility structure, used internally. You cannot do anything with it.

```c
struct JSON* json_new();
```

void json_parse(struct JSON* out, const char* data);
void json_delete(struct JSON* freed);
int json_is_valid(struct JSON* check);
int json_is_int(struct JSON* check);
int json_is_bool(struct JSON* check);
int json_is_string(struct JSON* check);
int json_is_array(struct JSON* check);
int json_is_object(struct JSON* check);
int json_get_int(struct JSON* get);
int json_get_bool(struct JSON* get);
const char* json_get_string(struct JSON* get);
int json_array_size(struct JSON* get);
struct JSON* json_array_element(struct JSON* array, int index);
int json_object_contains(struct JSON* get);
struct JSON* json_object_element(struct JSON* object, const char* elemName);