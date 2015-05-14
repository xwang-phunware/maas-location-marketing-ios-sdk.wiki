Fetch / Update user attribute has been changed to:

Fetch custom identifier:
````objective-c
[[PWLPAttributeManager sharedManager] fetchCustomIdentifierWithCompletion:^(NSString *identifier, NSError *error) {
    if (error) {
        // Handle the error
    } else {
        // Handle the custom identifier
    }
}];
````

Update custom identifier:
````objective-c
[[PWLPAttributeManager sharedManager] updateCustomIdentifier:identifier completion:^(NSError *error) {
    if (error) {
        // Handle the error
    }
}];
````