# Microsphere Java Framework - API Documentation

Welcome to the **Microsphere Java Framework** wiki! This documentation is auto-generated from the project source code and provides detailed information about each Java component.

## Project Information

- **Current Version:** `0.3.19-SNAPSHOT`
- **Java Compatibility:** Java 8, Java 11, Java 17, Java 21, Java 25
- **License:** Apache License 2.0
- **Repository:** [microsphere-projects/microsphere-java](https://github.com/microsphere-projects/microsphere-java)

## Modules

### microsphere-annotation-processor

**`io.microsphere.annotation.processor`**

- 📦 [ConfigurationPropertyAnnotationProcessor](io-microsphere-annotation-processor-ConfigurationPropertyAnnotationProcessor) - Class - Since 1.0.0
- 📦 [ConfigurationPropertyJSONElementVisitor](io-microsphere-annotation-processor-ConfigurationPropertyJSONElementVisitor) - Class - Since 1.0.0
- 📦 [FilerProcessor](io-microsphere-annotation-processor-FilerProcessor) - Class - Since 1.0.0
- 📦 [ResourceProcessor](io-microsphere-annotation-processor-ResourceProcessor) - Class - Since 1.0.0

### microsphere-annotation-test

**`io.microsphere.test.annotation.processing`**

- 📦 [AbstractAnnotationProcessingTest](io-microsphere-test-annotation-processing-AbstractAnnotationProcessingTest) - Class - Since 1.0.0
- 📦 [AnnotationProcessingTestProcessor](io-microsphere-test-annotation-processing-AnnotationProcessingTestProcessor) - Class - Since 1.0.0
- 📦 [CompilerInvocationInterceptor](io-microsphere-test-annotation-processing-CompilerInvocationInterceptor) - Class - Since 1.0.0

### microsphere-java-annotations

**`io.microsphere.annotation`**

- 🏷️ [ConfigurationProperty](io-microsphere-annotation-ConfigurationProperty) - Annotation - Since 1.0.0
- 🏷️ [Experimental](io-microsphere-annotation-Experimental) - Annotation - Since 1.0.0
- 🏷️ [Immutable](io-microsphere-annotation-Immutable) - Annotation - Since 1.0.0
- 🏷️ [Nonnull](io-microsphere-annotation-Nonnull) - Annotation
- 🏷️ [Nullable](io-microsphere-annotation-Nullable) - Annotation
- 🏷️ [Since](io-microsphere-annotation-Since) - Annotation - Since 1.0.0

**`io.microsphere.annotation.concurrent`**

- 🏷️ [NotThreadSafe](io-microsphere-annotation-concurrent-NotThreadSafe) - Annotation
- 🏷️ [ThreadSafe](io-microsphere-annotation-concurrent-ThreadSafe) - Annotation

### microsphere-java-core

**`io.microsphere.beans`**

- 📦 [BeanMetadata](io-microsphere-beans-BeanMetadata) - Class - Since 1.0.0
- 📦 [BeanProperty](io-microsphere-beans-BeanProperty) - Class - Since 1.0.0
- 📦 [BeanUtils](io-microsphere-beans-BeanUtils) - Class - Since 1.0.0
- 📦 [ConfigurationProperty](io-microsphere-beans-ConfigurationProperty) - Class - Since 1.0.0

**`io.microsphere.classloading`**

- 📦 [AbstractArtifactResourceResolver](io-microsphere-classloading-AbstractArtifactResourceResolver) - Class - Since 1.0.0
- 📦 [AbstractURLClassPathHandle](io-microsphere-classloading-AbstractURLClassPathHandle) - Class - Since 1.0.0
- 📦 [ArchiveFileArtifactResourceResolver](io-microsphere-classloading-ArchiveFileArtifactResourceResolver) - Class - Since 1.0.0
- 📦 [Artifact](io-microsphere-classloading-Artifact) - Class
- 📦 [ArtifactDetector](io-microsphere-classloading-ArtifactDetector) - Class - Since 1.0.0
- 🔌 [ArtifactResourceResolver](io-microsphere-classloading-ArtifactResourceResolver) - Interface
- 📦 [BannedArtifactClassLoadingExecutor](io-microsphere-classloading-BannedArtifactClassLoadingExecutor) - Class - Since 1.0.0
- 📦 [ClassicURLClassPathHandle](io-microsphere-classloading-ClassicURLClassPathHandle) - Class - Since 1.0.0
- 📦 [ManifestArtifactResourceResolver](io-microsphere-classloading-ManifestArtifactResourceResolver) - Class - Since 1.0.0
- 📦 [MavenArtifact](io-microsphere-classloading-MavenArtifact) - Class - Since 1.0.0
- 📦 [MavenArtifactResourceResolver](io-microsphere-classloading-MavenArtifactResourceResolver) - Class - Since 1.0.0
- 📦 [ModernURLClassPathHandle](io-microsphere-classloading-ModernURLClassPathHandle) - Class - Since 1.0.0
- 📦 [NoOpURLClassPathHandle](io-microsphere-classloading-NoOpURLClassPathHandle) - Class - Since 1.0.0
- 📦 [ServiceLoadingURLClassPathHandle](io-microsphere-classloading-ServiceLoadingURLClassPathHandle) - Class - Since 1.0.0
- 📦 [StreamArtifactResourceResolver](io-microsphere-classloading-StreamArtifactResourceResolver) - Class - Since 1.0.0
- 🔌 [URLClassPathHandle](io-microsphere-classloading-URLClassPathHandle) - Interface - Since 1.0.0

**`io.microsphere.collection`**

- 📦 [AbstractDeque](io-microsphere-collection-AbstractDeque) - Class - Since 1.0.0
- 📦 [ArrayEnumeration](io-microsphere-collection-ArrayEnumeration) - Class - Since 1.0.0
- 📦 [ArrayStack](io-microsphere-collection-ArrayStack) - Class - Since 1.0.0
- 📦 [CollectionUtils](io-microsphere-collection-CollectionUtils) - Class
- 📦 [DefaultEntry](io-microsphere-collection-DefaultEntry) - Class - Since 1.0.0
- 📦 [DelegatingDeque](io-microsphere-collection-DelegatingDeque) - Class - Since 1.0.0
- 📦 [DelegatingIterator](io-microsphere-collection-DelegatingIterator) - Class
- 📦 [DelegatingQueue](io-microsphere-collection-DelegatingQueue) - Class - Since 1.0.0
- 📦 [EmptyDeque](io-microsphere-collection-EmptyDeque) - Class - Since 1.0.0
- 📦 [EmptyIterable](io-microsphere-collection-EmptyIterable) - Class - Since 1.0.0
- 📦 [EmptyIterator](io-microsphere-collection-EmptyIterator) - Class
- 📦 [EnumerationIteratorAdapter](io-microsphere-collection-EnumerationIteratorAdapter) - Class - Since 1.0.0
- 📦 [EnumerationUtils](io-microsphere-collection-EnumerationUtils) - Class - Since 1.0.0
- 📦 [ImmutableEntry](io-microsphere-collection-ImmutableEntry) - Class
- 📦 [IterableAdapter](io-microsphere-collection-IterableAdapter) - Class - Since 1.0.0
- 📦 [Iterators](io-microsphere-collection-Iterators) - Class - Since 1.0.0
- 📦 [ListUtils](io-microsphere-collection-ListUtils) - Class - Since 1.0.0
- 📦 [Lists](io-microsphere-collection-Lists) - Class - Since 1.0.0
- 📦 [MapUtils](io-microsphere-collection-MapUtils) - Class - Since 1.0.0
- 📦 [Maps](io-microsphere-collection-Maps) - Class - Since 1.0.0
- 📦 [PropertiesUtils](io-microsphere-collection-PropertiesUtils) - Class - Since 1.0.0
- 📦 [QueueUtils](io-microsphere-collection-QueueUtils) - Class - Since 1.0.0
- 📦 [ReadOnlyIterator](io-microsphere-collection-ReadOnlyIterator) - Class
- 📦 [ReversedDeque](io-microsphere-collection-ReversedDeque) - Class - Since 1.0.0
- 📦 [SetUtils](io-microsphere-collection-SetUtils) - Class - Since 1.0.0
- 📦 [Sets](io-microsphere-collection-Sets) - Class - Since 1.0.0
- 📦 [SingletonDeque](io-microsphere-collection-SingletonDeque) - Class - Since 1.0.0
- 📦 [SingletonEnumeration](io-microsphere-collection-SingletonEnumeration) - Class - Since 1.0.0
- 📦 [SingletonIterator](io-microsphere-collection-SingletonIterator) - Class - Since 1.0.0
- 📦 [UnmodifiableDeque](io-microsphere-collection-UnmodifiableDeque) - Class - Since 1.0.0
- 📦 [UnmodifiableIterator](io-microsphere-collection-UnmodifiableIterator) - Class - Since 1.0.0
- 📦 [UnmodifiableQueue](io-microsphere-collection-UnmodifiableQueue) - Class - Since 1.0.0

**`io.microsphere.concurrent`**

- 📦 [CustomizedThreadFactory](io-microsphere-concurrent-CustomizedThreadFactory) - Class - Since 1.0.0
- 📦 [DelegatingBlockingQueue](io-microsphere-concurrent-DelegatingBlockingQueue) - Class - Since 1.0.0
- 📦 [DelegatingScheduledExecutorService](io-microsphere-concurrent-DelegatingScheduledExecutorService) - Class - Since 1.0.0
- 📦 [ExecutorUtils](io-microsphere-concurrent-ExecutorUtils) - Class - Since 1.0.0

**`io.microsphere.constants`**

- 🔌 [Constants](io-microsphere-constants-Constants) - Interface - Since 1.0.0
- 🔌 [FileConstants](io-microsphere-constants-FileConstants) - Interface - Since 1.0.0
- 🔌 [PathConstants](io-microsphere-constants-PathConstants) - Interface - Since 1.0.0
- 🔌 [PropertyConstants](io-microsphere-constants-PropertyConstants) - Interface - Since 1.0.0
- 🔌 [ProtocolConstants](io-microsphere-constants-ProtocolConstants) - Interface - Since 1.0.0
- 🔌 [ResourceConstants](io-microsphere-constants-ResourceConstants) - Interface - Since 1.0.0
- 🔌 [SeparatorConstants](io-microsphere-constants-SeparatorConstants) - Interface - Since 1.0.0
- 🔌 [SymbolConstants](io-microsphere-constants-SymbolConstants) - Interface - Since 1.0.0

**`io.microsphere.convert`**

- 📦 [AbstractConverter](io-microsphere-convert-AbstractConverter) - Class - Since 1.0.0
- 📦 [ByteArrayToObjectConverter](io-microsphere-convert-ByteArrayToObjectConverter) - Class - Since 1.0.0
- 🔌 [Converter](io-microsphere-convert-Converter) - Interface - Since 1.0.0
- 📦 [Converters](io-microsphere-convert-Converters) - Class - Since 1.0.0
- 📦 [MapToPropertiesConverter](io-microsphere-convert-MapToPropertiesConverter) - Class - Since 1.0.0
- 📦 [NumberToByteConverter](io-microsphere-convert-NumberToByteConverter) - Class - Since 1.0.0
- 📦 [NumberToCharacterConverter](io-microsphere-convert-NumberToCharacterConverter) - Class - Since 1.0.0
- 📦 [NumberToDoubleConverter](io-microsphere-convert-NumberToDoubleConverter) - Class - Since 1.0.0
- 📦 [NumberToFloatConverter](io-microsphere-convert-NumberToFloatConverter) - Class - Since 1.0.0
- 📦 [NumberToIntegerConverter](io-microsphere-convert-NumberToIntegerConverter) - Class - Since 1.0.0
- 📦 [NumberToLongConverter](io-microsphere-convert-NumberToLongConverter) - Class - Since 1.0.0
- 📦 [NumberToShortConverter](io-microsphere-convert-NumberToShortConverter) - Class - Since 1.0.0
- 📦 [ObjectToBooleanConverter](io-microsphere-convert-ObjectToBooleanConverter) - Class - Since 1.0.0
- 📦 [ObjectToByteArrayConverter](io-microsphere-convert-ObjectToByteArrayConverter) - Class - Since 1.0.0
- 📦 [ObjectToByteConverter](io-microsphere-convert-ObjectToByteConverter) - Class - Since 1.0.0
- 📦 [ObjectToCharacterConverter](io-microsphere-convert-ObjectToCharacterConverter) - Class - Since 1.0.0
- 📦 [ObjectToDoubleConverter](io-microsphere-convert-ObjectToDoubleConverter) - Class - Since 1.0.0
- 📦 [ObjectToFloatConverter](io-microsphere-convert-ObjectToFloatConverter) - Class - Since 1.0.0
- 📦 [ObjectToIntegerConverter](io-microsphere-convert-ObjectToIntegerConverter) - Class - Since 1.0.0
- 📦 [ObjectToLongConverter](io-microsphere-convert-ObjectToLongConverter) - Class - Since 1.0.0
- 📦 [ObjectToOptionalConverter](io-microsphere-convert-ObjectToOptionalConverter) - Class - Since 1.0.0
- 📦 [ObjectToShortConverter](io-microsphere-convert-ObjectToShortConverter) - Class - Since 1.0.0
- 📦 [ObjectToStringConverter](io-microsphere-convert-ObjectToStringConverter) - Class - Since 1.0.0
- 📦 [PropertiesToStringConverter](io-microsphere-convert-PropertiesToStringConverter) - Class - Since 1.0.0
- 🔌 [StringConverter](io-microsphere-convert-StringConverter) - Interface - Since 1.0.0
- 📦 [StringToBooleanConverter](io-microsphere-convert-StringToBooleanConverter) - Class - Since 1.0.0
- 📦 [StringToByteConverter](io-microsphere-convert-StringToByteConverter) - Class - Since 1.0.0
- 📦 [StringToCharArrayConverter](io-microsphere-convert-StringToCharArrayConverter) - Class - Since 1.0.0
- 📦 [StringToCharacterConverter](io-microsphere-convert-StringToCharacterConverter) - Class - Since 1.0.0
- 📦 [StringToClassConverter](io-microsphere-convert-StringToClassConverter) - Class - Since 1.0.0
- 📦 [StringToDoubleConverter](io-microsphere-convert-StringToDoubleConverter) - Class - Since 1.0.0
- 📦 [StringToDurationConverter](io-microsphere-convert-StringToDurationConverter) - Class - Since 1.0.0
- 📦 [StringToFloatConverter](io-microsphere-convert-StringToFloatConverter) - Class - Since 1.0.0
- 📦 [StringToInputStreamConverter](io-microsphere-convert-StringToInputStreamConverter) - Class - Since 1.0.0
- 📦 [StringToIntegerConverter](io-microsphere-convert-StringToIntegerConverter) - Class - Since 1.0.0
- 📦 [StringToLongConverter](io-microsphere-convert-StringToLongConverter) - Class - Since 1.0.0
- 📦 [StringToShortConverter](io-microsphere-convert-StringToShortConverter) - Class - Since 1.0.0
- 📦 [StringToStringConverter](io-microsphere-convert-StringToStringConverter) - Class - Since 1.0.0

**`io.microsphere.convert.multiple`**

- 🔌 [MultiValueConverter](io-microsphere-convert-multiple-MultiValueConverter) - Interface - Since 1.0.0
- 📦 [StringToArrayConverter](io-microsphere-convert-multiple-StringToArrayConverter) - Class - Since 1.0.0
- 📦 [StringToBlockingDequeConverter](io-microsphere-convert-multiple-StringToBlockingDequeConverter) - Class - Since 1.0.0
- 📦 [StringToBlockingQueueConverter](io-microsphere-convert-multiple-StringToBlockingQueueConverter) - Class - Since 1.0.0
- 📦 [StringToCollectionConverter](io-microsphere-convert-multiple-StringToCollectionConverter) - Class - Since 1.0.0
- 📦 [StringToDequeConverter](io-microsphere-convert-multiple-StringToDequeConverter) - Class - Since 1.0.0
- 📦 [StringToIterableConverter](io-microsphere-convert-multiple-StringToIterableConverter) - Class - Since 1.0.0
- 📦 [StringToListConverter](io-microsphere-convert-multiple-StringToListConverter) - Class - Since 1.0.0
- 🔌 [StringToMultiValueConverter](io-microsphere-convert-multiple-StringToMultiValueConverter) - Interface - Since 1.0.0
- 📦 [StringToNavigableSetConverter](io-microsphere-convert-multiple-StringToNavigableSetConverter) - Class - Since 1.0.0
- 📦 [StringToQueueConverter](io-microsphere-convert-multiple-StringToQueueConverter) - Class - Since 1.0.0
- 📦 [StringToSetConverter](io-microsphere-convert-multiple-StringToSetConverter) - Class - Since 1.0.0
- 📦 [StringToSortedSetConverter](io-microsphere-convert-multiple-StringToSortedSetConverter) - Class - Since 1.0.0
- 📦 [StringToTransferQueueConverter](io-microsphere-convert-multiple-StringToTransferQueueConverter) - Class - Since 1.0.0

**`io.microsphere.event`**

- 📦 [AbstractEventDispatcher](io-microsphere-event-AbstractEventDispatcher) - Class - Since 1.0.0
- 🔌 [ConditionalEventListener](io-microsphere-event-ConditionalEventListener) - Interface - Since 1.0.0
- 📦 [DirectEventDispatcher](io-microsphere-event-DirectEventDispatcher) - Class - Since 1.0.0
- 📦 [Event](io-microsphere-event-Event) - Class - Since 1.0.0
- 🔌 [EventDispatcher](io-microsphere-event-EventDispatcher) - Interface - Since 1.0.0
- 🔌 [EventListener](io-microsphere-event-EventListener) - Interface - Since 1.0.0
- 📦 [GenericEvent](io-microsphere-event-GenericEvent) - Class - Since 1.0.0
- 📦 [GenericEventListener](io-microsphere-event-GenericEventListener) - Class - Since 1.0.0
- 🔌 [Listenable](io-microsphere-event-Listenable) - Interface - Since 1.0.0
- 📦 [ParallelEventDispatcher](io-microsphere-event-ParallelEventDispatcher) - Class - Since 1.0.0

**`io.microsphere.filter`**

- 📦 [ClassFileJarEntryFilter](io-microsphere-filter-ClassFileJarEntryFilter) - Class - Since 1.0.0
- 🔌 [ClassFilter](io-microsphere-filter-ClassFilter) - Interface - Since 1.0.0
- 🔌 [Filter](io-microsphere-filter-Filter) - Interface - Since 1.0.0
- 🔢 [FilterOperator](io-microsphere-filter-FilterOperator) - Enum - Since 1.0.0
- 📦 [FilterUtils](io-microsphere-filter-FilterUtils) - Class - Since 1.0.0
- 🔌 [JarEntryFilter](io-microsphere-filter-JarEntryFilter) - Interface - Since 1.0.0
- 📦 [PackageNameClassFilter](io-microsphere-filter-PackageNameClassFilter) - Class - Since 1.0.0
- 📦 [PackageNameClassNameFilter](io-microsphere-filter-PackageNameClassNameFilter) - Class - Since 1.0.0
- 📦 [TrueClassFilter](io-microsphere-filter-TrueClassFilter) - Class - Since 1.0.0

**`io.microsphere.internal.reflect`**

- 📦 [ConstantPoolUtils](io-microsphere-internal-reflect-ConstantPoolUtils) - Class - Since 1.0.0

**`io.microsphere.invoke`**

- 📦 [MethodHandleUtils](io-microsphere-invoke-MethodHandleUtils) - Class - Since 1.0.0
- 📦 [MethodHandlesLookupUtils](io-microsphere-invoke-MethodHandlesLookupUtils) - Class - Since 1.0.0

**`io.microsphere.io`**

- 📦 [FastByteArrayInputStream](io-microsphere-io-FastByteArrayInputStream) - Class - Since 1.0.0
- 📦 [FastByteArrayOutputStream](io-microsphere-io-FastByteArrayOutputStream) - Class - Since 1.0.0
- 📦 [FileUtils](io-microsphere-io-FileUtils) - Class - Since 1.0.0
- 🔌 [FileWatchService](io-microsphere-io-FileWatchService) - Interface - Since 1.0.0
- 📦 [IOUtils](io-microsphere-io-IOUtils) - Class - Since 1.0.0
- 📦 [StandardFileWatchService](io-microsphere-io-StandardFileWatchService) - Class - Since 1.0.0
- 📦 [StringBuilderWriter](io-microsphere-io-StringBuilderWriter) - Class

**`io.microsphere.io.event`**

- 📦 [FileChangedEvent](io-microsphere-io-event-FileChangedEvent) - Class - Since 1.0.0
- 🔌 [FileChangedListener](io-microsphere-io-event-FileChangedListener) - Interface - Since 1.0.0
- 📦 [LoggingFileChangedListener](io-microsphere-io-event-LoggingFileChangedListener) - Class - Since 1.0.0

**`io.microsphere.io.filter`**

- 📦 [DirectoryFileFilter](io-microsphere-io-filter-DirectoryFileFilter) - Class - Since 1.0.0
- 📦 [FileExtensionFilter](io-microsphere-io-filter-FileExtensionFilter) - Class - Since 1.0.0
- 🔌 [IOFileFilter](io-microsphere-io-filter-IOFileFilter) - Interface - Since 1.0.0
- 📦 [NameFileFilter](io-microsphere-io-filter-NameFileFilter) - Class - Since 1.0.0
- 📦 [TrueFileFilter](io-microsphere-io-filter-TrueFileFilter) - Class - Since 1.0.0

**`io.microsphere.io.scanner`**

- 🔌 [Scanner](io-microsphere-io-scanner-Scanner) - Interface - Since 1.0.0
- 📦 [SimpleClassScanner](io-microsphere-io-scanner-SimpleClassScanner) - Class - Since 1.0.0
- 📦 [SimpleFileScanner](io-microsphere-io-scanner-SimpleFileScanner) - Class - Since 1.0.0
- 📦 [SimpleJarEntryScanner](io-microsphere-io-scanner-SimpleJarEntryScanner) - Class - Since 1.0.0

**`io.microsphere.io.serializer`**

- 📦 [AbstractSerializer](io-microsphere-io-serializer-AbstractSerializer) - Class - Since 1.0.0
- 📦 [BooleanSerializer](io-microsphere-io-serializer-BooleanSerializer) - Class - Since 1.0.0
- 📦 [ByteSerializer](io-microsphere-io-serializer-ByteSerializer) - Class - Since 1.0.0
- 📦 [CharacterSerializer](io-microsphere-io-serializer-CharacterSerializer) - Class - Since 1.0.0
- 📦 [DefaultDeserializer](io-microsphere-io-serializer-DefaultDeserializer) - Class - Since 1.0.0
- 📦 [DefaultSerializer](io-microsphere-io-serializer-DefaultSerializer) - Class - Since 1.0.0
- 🔌 [Deserializer](io-microsphere-io-serializer-Deserializer) - Interface - Since 1.0.0
- 📦 [Deserializers](io-microsphere-io-serializer-Deserializers) - Class - Since 1.0.0
- 📦 [DoubleSerializer](io-microsphere-io-serializer-DoubleSerializer) - Class - Since 1.0.0
- 📦 [EnumSerializer](io-microsphere-io-serializer-EnumSerializer) - Class - Since 1.0.0
- 📦 [FloatSerializer](io-microsphere-io-serializer-FloatSerializer) - Class - Since 1.0.0
- 📦 [IntegerSerializer](io-microsphere-io-serializer-IntegerSerializer) - Class - Since 1.0.0
- 📦 [LongSerializer](io-microsphere-io-serializer-LongSerializer) - Class - Since 1.0.0
- 🔌 [Serializer](io-microsphere-io-serializer-Serializer) - Interface - Since 1.0.0
- 📦 [Serializers](io-microsphere-io-serializer-Serializers) - Class - Since 1.0.0
- 📦 [ShortSerializer](io-microsphere-io-serializer-ShortSerializer) - Class - Since 1.0.0
- 📦 [StringDeserializer](io-microsphere-io-serializer-StringDeserializer) - Class - Since 1.0.0
- 📦 [StringSerializer](io-microsphere-io-serializer-StringSerializer) - Class - Since 1.0.0

**`io.microsphere.json`**

- 📦 [JSON](io-microsphere-json-JSON) - Class
- 📦 [JSONArray](io-microsphere-json-JSONArray) - Class
- 📦 [JSONException](io-microsphere-json-JSONException) - Class
- 📦 [JSONObject](io-microsphere-json-JSONObject) - Class
- 📦 [JSONStringer](io-microsphere-json-JSONStringer) - Class
- 📦 [JSONTokener](io-microsphere-json-JSONTokener) - Class
- 📦 [JSONUtils](io-microsphere-json-JSONUtils) - Class - Since 1.0.0

**`io.microsphere.lang`**

- 📦 [ClassDataRepository](io-microsphere-lang-ClassDataRepository) - Class - Since 1.0.0
- 🔌 [DelegatingWrapper](io-microsphere-lang-DelegatingWrapper) - Interface - Since 1.0.0
- 📦 [Deprecation](io-microsphere-lang-Deprecation) - Class - Since 1.0.0
- 📦 [MutableInteger](io-microsphere-lang-MutableInteger) - Class - Since 1.0.0
- 🔌 [Prioritized](io-microsphere-lang-Prioritized) - Interface - Since 1.0.0
- 🔌 [Wrapper](io-microsphere-lang-Wrapper) - Interface
- 🔌 [WrapperProcessor](io-microsphere-lang-WrapperProcessor) - Interface - Since 1.0.0

**`io.microsphere.lang.function`**

- 🔌 [Predicates](io-microsphere-lang-function-Predicates) - Interface - Since 1.0.0
- 🔌 [Streams](io-microsphere-lang-function-Streams) - Interface - Since 1.0.0
- 🔌 [ThrowableAction](io-microsphere-lang-function-ThrowableAction) - Interface - Since 1.0.0
- 🔌 [ThrowableBiConsumer](io-microsphere-lang-function-ThrowableBiConsumer) - Interface - Since 1.0.0
- 🔌 [ThrowableBiFunction](io-microsphere-lang-function-ThrowableBiFunction) - Interface
- 🔌 [ThrowableConsumer](io-microsphere-lang-function-ThrowableConsumer) - Interface
- 🔌 [ThrowableFunction](io-microsphere-lang-function-ThrowableFunction) - Interface - Since 1.0.0
- 🔌 [ThrowableSupplier](io-microsphere-lang-function-ThrowableSupplier) - Interface - Since 1.0.0

**`io.microsphere.lang.invoke`**

- 📦 [LambdaUtils](io-microsphere-lang-invoke-LambdaUtils) - Class - Since 1.0.0

**`io.microsphere.logging`**

- 📦 [ACLLoggerFactory](io-microsphere-logging-ACLLoggerFactory) - Class - Since 1.0.0
- 📦 [AbstractLogger](io-microsphere-logging-AbstractLogger) - Class - Since 1.0.0
- 📦 [JDKLoggerFactory](io-microsphere-logging-JDKLoggerFactory) - Class - Since 1.0.0
- 🔌 [Logger](io-microsphere-logging-Logger) - Interface - Since 1.0.0
- 📦 [LoggerFactory](io-microsphere-logging-LoggerFactory) - Class - Since 1.0.0
- 📦 [LoggerUtils](io-microsphere-logging-LoggerUtils) - Class - Since 1.0.0
- 📦 [NoOpLogger](io-microsphere-logging-NoOpLogger) - Class
- 📦 [NoOpLoggerFactory](io-microsphere-logging-NoOpLoggerFactory) - Class - Since 1.0.0
- 📦 [Sfl4jLoggerFactory](io-microsphere-logging-Sfl4jLoggerFactory) - Class - Since 1.0.0

**`io.microsphere.management`**

- 📦 [JmxUtils](io-microsphere-management-JmxUtils) - Class - Since 1.0.0
- 📦 [MBeanAttribute](io-microsphere-management-MBeanAttribute) - Class - Since 1.0.0
- 📦 [ManagementUtils](io-microsphere-management-ManagementUtils) - Class - Since 1.0.0

**`io.microsphere.management.builder`**

- 📦 [MBeanAttributeInfoBuilder](io-microsphere-management-builder-MBeanAttributeInfoBuilder) - Class - Since 1.0.0
- 📦 [MBeanConstructorInfoBuilder](io-microsphere-management-builder-MBeanConstructorInfoBuilder) - Class - Since 1.0.0
- 📦 [MBeanDescribableBuilder](io-microsphere-management-builder-MBeanDescribableBuilder) - Class - Since 1.0.0
- 📦 [MBeanExecutableInfoBuilder](io-microsphere-management-builder-MBeanExecutableInfoBuilder) - Class - Since 1.0.0
- 📦 [MBeanFeatureInfoBuilder](io-microsphere-management-builder-MBeanFeatureInfoBuilder) - Class - Since 1.0.0
- 📦 [MBeanInfoBuilder](io-microsphere-management-builder-MBeanInfoBuilder) - Class - Since 1.0.0
- 📦 [MBeanNotificationInfoBuilder](io-microsphere-management-builder-MBeanNotificationInfoBuilder) - Class - Since 1.0.0
- 📦 [MBeanOperationInfoBuilder](io-microsphere-management-builder-MBeanOperationInfoBuilder) - Class - Since 1.0.0
- 📦 [MBeanParameterInfoBuilder](io-microsphere-management-builder-MBeanParameterInfoBuilder) - Class - Since 1.0.0

**`io.microsphere.metadata`**

- 📦 [AdditionalMetadataResourceConfigurationPropertyLoader](io-microsphere-metadata-AdditionalMetadataResourceConfigurationPropertyLoader) - Class - Since 1.0.0
- 📦 [ClassPathResourceConfigurationPropertyLoader](io-microsphere-metadata-ClassPathResourceConfigurationPropertyLoader) - Class - Since 1.0.0
- 🔌 [ConfigurationPropertyGenerator](io-microsphere-metadata-ConfigurationPropertyGenerator) - Interface - Since 1.0.0
- 🔌 [ConfigurationPropertyLoader](io-microsphere-metadata-ConfigurationPropertyLoader) - Interface - Since 1.0.0
- 🔌 [ConfigurationPropertyReader](io-microsphere-metadata-ConfigurationPropertyReader) - Interface - Since 1.0.0
- 📦 [DefaultConfigurationPropertyGenerator](io-microsphere-metadata-DefaultConfigurationPropertyGenerator) - Class - Since 1.0.0
- 📦 [DefaultConfigurationPropertyReader](io-microsphere-metadata-DefaultConfigurationPropertyReader) - Class - Since 1.0.0
- 📦 [MetadataResourceConfigurationPropertyLoader](io-microsphere-metadata-MetadataResourceConfigurationPropertyLoader) - Class - Since 1.0.0
- 📦 [ReflectiveConfigurationPropertyGenerator](io-microsphere-metadata-ReflectiveConfigurationPropertyGenerator) - Class - Since 1.0.0

**`io.microsphere.misc`**

- 📦 [UnsafeUtils](io-microsphere-misc-UnsafeUtils) - Class - Since 1.0.0

**`io.microsphere.net`**

- 📦 [CompositeSubProtocolURLConnectionFactory](io-microsphere-net-CompositeSubProtocolURLConnectionFactory) - Class - Since 1.0.0
- 📦 [CompositeURLStreamHandlerFactory](io-microsphere-net-CompositeURLStreamHandlerFactory) - Class - Since 1.0.0
- 📦 [DelegatingURLConnection](io-microsphere-net-DelegatingURLConnection) - Class - Since 1.0.0
- 📦 [DelegatingURLStreamHandlerFactory](io-microsphere-net-DelegatingURLStreamHandlerFactory) - Class - Since 1.0.0
- 📦 [ExtendableProtocolURLStreamHandler](io-microsphere-net-ExtendableProtocolURLStreamHandler) - Class - Since 1.0.0
- 📦 [MutableURLStreamHandlerFactory](io-microsphere-net-MutableURLStreamHandlerFactory) - Class - Since 1.0.0
- 📦 [ServiceLoaderURLStreamHandlerFactory](io-microsphere-net-ServiceLoaderURLStreamHandlerFactory) - Class - Since 1.0.0
- 📦 [StandardURLStreamHandlerFactory](io-microsphere-net-StandardURLStreamHandlerFactory) - Class - Since 1.0.0
- 🔌 [SubProtocolURLConnectionFactory](io-microsphere-net-SubProtocolURLConnectionFactory) - Interface - Since 1.0.0
- 📦 [URLUtils](io-microsphere-net-URLUtils) - Class - Since 1.0.0

**`io.microsphere.net.classpath`**

- 📦 [Handler](io-microsphere-net-classpath-Handler) - Class - Since 1.0.0

**`io.microsphere.net.console`**

- 📦 [ConsoleURLConnection](io-microsphere-net-console-ConsoleURLConnection) - Class - Since 1.0.0
- 📦 [Handler](io-microsphere-net-console-Handler) - Class - Since 1.0.0

**`io.microsphere.nio.charset`**

- 📦 [CharsetUtils](io-microsphere-nio-charset-CharsetUtils) - Class - Since 1.0.0

**`io.microsphere.nio.file`**

- 📦 [Files](io-microsphere-nio-file-Files) - Class - Since 1.0.0

**`io.microsphere.process`**

- 📦 [ClassicProcessIdResolver](io-microsphere-process-ClassicProcessIdResolver) - Class - Since 1.0.0
- 📦 [ModernProcessIdResolver](io-microsphere-process-ModernProcessIdResolver) - Class - Since 1.0.0
- 📦 [ProcessExecutor](io-microsphere-process-ProcessExecutor) - Class - Since 1.0.0
- 🔌 [ProcessIdResolver](io-microsphere-process-ProcessIdResolver) - Interface - Since 1.0.0
- 📦 [ProcessManager](io-microsphere-process-ProcessManager) - Class - Since 1.0.0
- 📦 [VirtualMachineProcessIdResolver](io-microsphere-process-VirtualMachineProcessIdResolver) - Class - Since 1.0.0

**`io.microsphere.reflect`**

- 📦 [AccessibleObjectUtils](io-microsphere-reflect-AccessibleObjectUtils) - Class - Since 1.0.0
- 📦 [ClassDefinition](io-microsphere-reflect-ClassDefinition) - Class - Since 1.0.0
- 📦 [ConstructorDefinition](io-microsphere-reflect-ConstructorDefinition) - Class - Since 1.0.0
- 📦 [ConstructorUtils](io-microsphere-reflect-ConstructorUtils) - Class - Since 1.0.0
- 📦 [ExecutableDefinition](io-microsphere-reflect-ExecutableDefinition) - Class - Since 1.0.0
- 📦 [ExecutableUtils](io-microsphere-reflect-ExecutableUtils) - Class - Since 1.0.0
- 📦 [FieldDefinition](io-microsphere-reflect-FieldDefinition) - Class - Since 1.0.0
- 📦 [FieldUtils](io-microsphere-reflect-FieldUtils) - Class - Since 1.0.0
- 📦 [JavaType](io-microsphere-reflect-JavaType) - Class - Since 1.0.0
- 📦 [MemberDefinition](io-microsphere-reflect-MemberDefinition) - Class - Since 1.0.0
- 📦 [MemberUtils](io-microsphere-reflect-MemberUtils) - Class - Since 1.0.0
- 📦 [MethodDefinition](io-microsphere-reflect-MethodDefinition) - Class - Since 1.0.0
- 📦 [MethodUtils](io-microsphere-reflect-MethodUtils) - Class - Since 1.0.0
- 🔢 [Modifier](io-microsphere-reflect-Modifier) - Enum - Since 1.0.0
- 📦 [MultipleType](io-microsphere-reflect-MultipleType) - Class - Since 1.0.0
- 📦 [ProxyUtils](io-microsphere-reflect-ProxyUtils) - Class - Since 1.0.0
- 📦 [ReflectionUtils](io-microsphere-reflect-ReflectionUtils) - Class - Since 1.0.0
- 📦 [ReflectiveDefinition](io-microsphere-reflect-ReflectiveDefinition) - Class - Since 1.0.0
- 📦 [TypeUtils](io-microsphere-reflect-TypeUtils) - Class - Since 1.0.0

**`io.microsphere.reflect.generics`**

- 📦 [ParameterizedTypeImpl](io-microsphere-reflect-generics-ParameterizedTypeImpl) - Class - Since 1.0.0
- 📦 [TypeArgument](io-microsphere-reflect-generics-TypeArgument) - Class - Since 1.0.0

**`io.microsphere.security`**

- 📦 [SecurityUtils](io-microsphere-security-SecurityUtils) - Class - Since 1.0.0

**`io.microsphere.text`**

- 📦 [FormatUtils](io-microsphere-text-FormatUtils) - Class - Since 1.0.0

**`io.microsphere.util`**

- 📦 [AnnotationUtils](io-microsphere-util-AnnotationUtils) - Class - Since 1.0.0
- 📦 [ArrayUtils](io-microsphere-util-ArrayUtils) - Class - Since 1.0.0
- 📦 [Assert](io-microsphere-util-Assert) - Class - Since 1.0.0
- 📦 [BaseUtils](io-microsphere-util-BaseUtils) - Class - Since 1.0.0
- 📦 [CharSequenceComparator](io-microsphere-util-CharSequenceComparator) - Class - Since 1.0.0
- 📦 [CharSequenceUtils](io-microsphere-util-CharSequenceUtils) - Class - Since 1.0.0
- 📦 [ClassLoaderUtils](io-microsphere-util-ClassLoaderUtils) - Class - Since 1.0.0
- 📦 [ClassPathUtils](io-microsphere-util-ClassPathUtils) - Class - Since 1.0.0
- 📦 [ClassUtils](io-microsphere-util-ClassUtils) - Class - Since 1.0.0
- 📦 [Compatible](io-microsphere-util-Compatible) - Class
- 📦 [Configurer](io-microsphere-util-Configurer) - Class - Since 1.0.0
- 📦 [ExceptionUtils](io-microsphere-util-ExceptionUtils) - Class - Since 1.0.0
- 📦 [Functional](io-microsphere-util-Functional) - Class - Since 1.0.0
- 📦 [HierarchicalClassComparator](io-microsphere-util-HierarchicalClassComparator) - Class - Since 1.0.0
- 📦 [IterableUtils](io-microsphere-util-IterableUtils) - Class - Since 1.0.0
- 📦 [NumberUtils](io-microsphere-util-NumberUtils) - Class - Since 1.0.0
- 📦 [ObjectUtils](io-microsphere-util-ObjectUtils) - Class - Since 1.0.0
- 📦 [PriorityComparator](io-microsphere-util-PriorityComparator) - Class - Since 1.0.0
- 📦 [PropertyResourceBundleControl](io-microsphere-util-PropertyResourceBundleControl) - Class - Since 1.0.0
- 📦 [PropertyResourceBundleUtils](io-microsphere-util-PropertyResourceBundleUtils) - Class - Since 1.0.0
- 📦 [ServiceLoaderUtils](io-microsphere-util-ServiceLoaderUtils) - Class - Since 1.0.0
- 📦 [ShutdownHookCallbacksThread](io-microsphere-util-ShutdownHookCallbacksThread) - Class - Since 1.0.0
- 📦 [ShutdownHookUtils](io-microsphere-util-ShutdownHookUtils) - Class - Since 1.0.0
- 📦 [SizeUtils](io-microsphere-util-SizeUtils) - Class - Since 1.0.0
- 📦 [StackTraceUtils](io-microsphere-util-StackTraceUtils) - Class - Since 1.0.0
- 📦 [StopWatch](io-microsphere-util-StopWatch) - Class - Since 1.0.0
- 📦 [StringUtils](io-microsphere-util-StringUtils) - Class - Since 1.0.0
- 📦 [SystemUtils](io-microsphere-util-SystemUtils) - Class - Since 1.0.0
- 📦 [ThrowableUtils](io-microsphere-util-ThrowableUtils) - Class - Since 1.0.0
- 📦 [TypeFinder](io-microsphere-util-TypeFinder) - Class - Since 1.0.0
- 🔌 [Utils](io-microsphere-util-Utils) - Interface - Since 1.0.0
- 📦 [ValueHolder](io-microsphere-util-ValueHolder) - Class - Since 1.0.0
- 📦 [Version](io-microsphere-util-Version) - Class - Since 1.0.0
- 📦 [VersionUtils](io-microsphere-util-VersionUtils) - Class - Since 1.0.0

**`io.microsphere.util.jar`**

- 📦 [JarUtils](io-microsphere-util-jar-JarUtils) - Class - Since 1.0.0

### microsphere-java-test

**`io.microsphere.test.annotation`**

- 🏷️ [TestAnnotation](io-microsphere-test-annotation-TestAnnotation) - Annotation - Since 1.0.0

**`io.microsphere.test.model`**

- 📦 [Ancestor](io-microsphere-test-model-Ancestor) - Class - Since 1.0.0
- 📦 [ArrayTypeModel](io-microsphere-test-model-ArrayTypeModel) - Class - Since 1.0.0
- 📦 [CollectionTypeModel](io-microsphere-test-model-CollectionTypeModel) - Class - Since 1.0.0
- 🔢 [Color](io-microsphere-test-model-Color) - Enum - Since 1.0.0
- 📦 [ConfigurationPropertyModel](io-microsphere-test-model-ConfigurationPropertyModel) - Class - Since 1.0.0
- 📦 [MapTypeModel](io-microsphere-test-model-MapTypeModel) - Class - Since 1.0.0
- 📦 [Model](io-microsphere-test-model-Model) - Class - Since 1.0.0
- 📦 [Parent](io-microsphere-test-model-Parent) - Class - Since 1.0.0
- 📦 [PrimitiveTypeModel](io-microsphere-test-model-PrimitiveTypeModel) - Class - Since 1.0.0
- 📦 [SimpleTypeModel](io-microsphere-test-model-SimpleTypeModel) - Class - Since 1.0.0
- 📦 [StringArrayList](io-microsphere-test-model-StringArrayList) - Class - Since 1.0.0

**`io.microsphere.test.service`**

- 📦 [DefaultTestService](io-microsphere-test-service-DefaultTestService) - Class - Since 1.0.0
- 📦 [GenericTestService](io-microsphere-test-service-GenericTestService) - Class - Since 1.0.0
- 🔌 [TestService](io-microsphere-test-service-TestService) - Interface - Since 1.0.0
- 📦 [TestServiceImpl](io-microsphere-test-service-TestServiceImpl) - Class - Since 1.0.0

### microsphere-jdk-tools

**`io.microsphere.jdk.tools.compiler`**

- 📦 [Compiler](io-microsphere-jdk-tools-compiler-Compiler) - Class - Since 1.0.0

### microsphere-lang-model

**`io.microsphere.lang.model.element`**

- 📦 [StringAnnotationValue](io-microsphere-lang-model-element-StringAnnotationValue) - Class - Since 1.0.0

**`io.microsphere.lang.model.util`**

- 📦 [AnnotatedElementJSONElementVisitor](io-microsphere-lang-model-util-AnnotatedElementJSONElementVisitor) - Class - Since 1.0.0
- 🔌 [AnnotationUtils](io-microsphere-lang-model-util-AnnotationUtils) - Interface - Since 1.0.0
- 🔌 [ClassUtils](io-microsphere-lang-model-util-ClassUtils) - Interface - Since 1.0.0
- 🔌 [ConstructorUtils](io-microsphere-lang-model-util-ConstructorUtils) - Interface - Since 1.0.0
- 🔌 [ElementUtils](io-microsphere-lang-model-util-ElementUtils) - Interface - Since 1.0.0
- 📦 [ExecutableElementComparator](io-microsphere-lang-model-util-ExecutableElementComparator) - Class - Since 1.0.0
- 🔌 [FieldUtils](io-microsphere-lang-model-util-FieldUtils) - Interface - Since 1.0.0
- 📦 [JSONAnnotationValueVisitor](io-microsphere-lang-model-util-JSONAnnotationValueVisitor) - Class - Since 1.0.0
- 📦 [JSONElementVisitor](io-microsphere-lang-model-util-JSONElementVisitor) - Class - Since 1.0.0
- 🔌 [LoggerUtils](io-microsphere-lang-model-util-LoggerUtils) - Interface - Since 1.0.0
- 🔌 [MemberUtils](io-microsphere-lang-model-util-MemberUtils) - Interface - Since 1.0.0
- 🔌 [MessagerUtils](io-microsphere-lang-model-util-MessagerUtils) - Interface - Since 1.0.0
- 🔌 [MethodUtils](io-microsphere-lang-model-util-MethodUtils) - Interface - Since 1.0.0
- 📦 [ResolvableAnnotationValueVisitor](io-microsphere-lang-model-util-ResolvableAnnotationValueVisitor) - Class - Since 1.0.0
- 🔌 [TypeUtils](io-microsphere-lang-model-util-TypeUtils) - Interface - Since 1.0.0

## Quick Links

- [Getting Started](https://github.com/microsphere-projects/microsphere-java#getting-started)
- [Building from Source](https://github.com/microsphere-projects/microsphere-java#building-from-source)
- [Contributing](https://github.com/microsphere-projects/microsphere-java#contributing)
- [JavaDoc](https://javadoc.io/doc/io.github.microsphere-projects)

---

*This wiki is auto-generated from the source code of [microsphere-java](https://github.com/microsphere-projects/microsphere-java). To update, trigger the `wiki-publish` workflow.*
