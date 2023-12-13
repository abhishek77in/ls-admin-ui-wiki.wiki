
![Screenshot 2023-12-13 at 4 42 50 PM](https://github.com/abhishek77in/ls-admin-ui-wiki/assets/56148328/de5670cf-de47-4d93-af66-96207c1117f2)

```haml

-# Normal checkbox with label
.flex.items-center.gap-2
  %input.focus:ring-indigo-500.h-4.w-4.text-indigo-600.border-gray-300.bg-gray-100.rounded.accent-indigo-500{:type => "checkbox"}/
  %label.text-sm.text-gray-700.font-medium Label

-# Inline checkbox with label
.flex.items-center.mb-2.py-2
  .w-28
    %label.text-sm.text-gray-700.font-medium Label text here
  .flex-grow
    %input.focus:ring-indigo-500.h-4.w-4.text-indigo-600.border-gray-300.bg-gray-100.rounded.accent-indigo-500{:type => "checkbox"}/
```