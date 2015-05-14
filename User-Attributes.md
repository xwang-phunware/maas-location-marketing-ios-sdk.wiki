Interact with Profile Attributes
--------------

The PWLocalpoint provides the ability to manager customer's profile attributes. The following methods in `PWLPAttributeManager` facilitate this: 

Fetch profile attributes metadata:
````objective-c
[[PWLPAttributeManager sharedManager] fetchProfileAttributeMetadataWithCompletion:^(NSArray *attributes, NSError *error) {
    if (error) {
        // Handle the error
    } else {
        // Handle the returned attributes
    }
}];
````

Fetch related profile attributes for current device:
````objective-c
[[PWLPAttributeManager sharedManager] fetchProfileAttributesWithCompletion:^(NSArray *attributes, NSError *error) {
    if (error) {
        // Handle the error
    } else {
        // Handle the returned attributes
    }
}];
````

Update profile attributes for current device:
````objective-c
[[PWLPAttributeManager sharedManager] updateProfileAttributes:updateAttributes completion:^(NSError *error) {
    if (error) {
        // Handle the error
    }
}];
````




Interact with Custom Identifier
--------------

The PWLocalpoint provides the ability to manager custom identifier. The following methods in `PWLPAttributeManager` facilitate this: 

Fetch related custom identifier for current device:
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