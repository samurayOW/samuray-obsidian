
### SCSS syntax
```scss
@mixin button-base() {
  @include typography(button);
  @include ripple-surface;
  @include ripple-radius-bounded;

  display: inline-flex;
  position: relative;
  height: $button-height;
  border: none;
  vertical-align: middle;

  &:hover {
    cursor: pointer;
  }

  &:disabled {
    color: $mdc-button-disabled-ink-color;
    cursor: default;
    pointer-events: none;
  }
}
```

### SASS syntax
```scss
@mixin button-base()
  @include typography(button)
  @include ripple-surface
  @include ripple-radius-bounded

  display: inline-flex
  position: relative
  height: $button-height
  border: none
  vertical-align: middle

  &:hover
    cursor: pointer

  &:disabled
    color: $mdc-button-disabled-ink-color
    cursor: default
    pointer-events: none
```

### Variables
```scss
$base-color: #c6538c;
$border-dark: rgba($base-color, 0.88);

.alert {
  border: 1px solid $border-dark;
}
```

### Nesting
```scss
.alert, .warning {
  ul, p {
    margin-right: 0;
    margin-left: 0;
    padding-bottom: 0;
  }
}
```

### Partials
```scss
// _variables.scss
$bg: #ead2a8;
$primary: SlateBlue;

// _base.scss
@use "variables";
body {
	background: variables.$bg;
	...
}

// style.scss
@use "variables" as var;
@use "base";
h1 {
	color: var.$primary;
}
```

### Parent Selector
```scss
.btn {
	border: 0;
	border-radius: 5px;
	background: #444;
	
	&:hover {
		background: #800;
	}
	
	&-primary {
		background: #3ab5e9;
	}
	
	.container & {
		text-align: right;
	}
}
```

### Mixins
```scss
@mixin btn($col: #444) {
	background: $col;
	border-radius: 5px;
	...
}

.btn {
	@include btn;
}

.btn-primary {
	@include btn($col: #3ab5e9);
	color: yellow;
}
```

### Extend
```scss
.btn {
	border: 0;
	
	&-primary {
		@extend .btn;
		background: #3ab5e9;
	}
	
	&-secondary {
		@extend .btn;
		background: orange;
	}
}
```