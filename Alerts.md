# Alerts with icons

```haml
    .mb-4.bg-blue-100.rounded-md.p-4.text-sm.text-blue-700.flex
      = raw exclamation_circle("inline flex-shrink-0 h-5 w-5 mr-2 text-blue-500")
      Info alert!

    .mb-4.bg-green-100.rounded-md.p-4.text-sm.text-green-700.flex
      = raw check_solid("inline flex-shrink-0 h-5 w-5 mr-2 text-green-500")
      Success alert!

    .mb-4.bg-red-100.rounded-md.p-4.text-sm.text-red-700.flex
      = raw exclamation_circle("inline flex-shrink-0 h-5 w-5 mr-2 text-red-500")
      Danger alert!

    .mb-4.bg-yellow-100.rounded-md.p-4.text-sm.text-yellow-700.flex
      = raw exclamation_solid("inline flex-shrink-0 h-5 w-5 mr-2 text-yellow-500")
      Warning alert!

    .mb-4.bg-white.border.border-gray-300.rounded-md.p-4.text-sm.text-gray-700.flex
      = raw exclamation_circle("inline flex-shrink-0 h-5 w-5 mr-2 text-gray-500")
      white alert!
```


