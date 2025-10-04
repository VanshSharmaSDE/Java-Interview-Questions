# Exception Handling & Multithreading (500 Questions)

## 🟢 Beginner Level (Questions 1501-1700)

### Exception Handling Basics (Questions 1501-1600)

1501. What is an exception in Java?
1502. What is error handling?
1503. What is the difference between Error and Exception?
1504. What is the Throwable class?
1505. What is the Exception class hierarchy?
1506. What are checked exceptions?
1507. What are unchecked exceptions?
1508. What is the difference between checked and unchecked exceptions?
1509. What is RuntimeException?
1510. What are common RuntimeExceptions?
1511. What is NullPointerException?
1512. What is ArrayIndexOutOfBoundsException?
1513. What is ClassCastException?
1514. What is IllegalArgumentException?
1515. What is IllegalStateException?
1516. What is NumberFormatException?
1517. What is ArithmeticException?
1518. What are common checked exceptions?
1519. What is IOException?
1520. What is SQLException?
1521. What is ClassNotFoundException?
1522. What is FileNotFoundException?
1523. What is the try-catch block?
1524. How do you handle exceptions?
1525. What is the syntax of try-catch?
1526. Can you have multiple catch blocks?
1527. What is the order of catch blocks?
1528. What is the finally block?
1529. When is finally block executed?
1530. Is finally always executed?
1531. What happens if exception occurs in finally?
1532. Can you have try without catch?
1533. Can you have try without finally?
1534. What is try-with-resources?
1535. What is the AutoCloseable interface?
1536. What is the Closeable interface?
1537. What is the close() method?
1538. What is the advantage of try-with-resources?
1539. Can you have multiple resources in try-with-resources?
1540. What is the throw keyword?
1541. What is the throws keyword?
1542. What is the difference between throw and throws?
1543. How do you throw an exception?
1544. How do you declare exceptions in method signature?
1545. What is exception propagation?
1546. What is the call stack?
1547. How does exception propagate up the call stack?
1548. What happens if exception is not caught?
1549. What is the default exception handler?
1550. What is the printStackTrace() method?
1551. What is the getMessage() method?
1552. What is the getLocalizedMessage() method?
1553. What is the getCause() method?
1554. What is the getSuppressed() method?
1555. What is exception chaining?
1556. What is the initCause() method?
1557. What is a suppressed exception?
1558. What is the addSuppressed() method?
1559. How do you create custom exceptions?
1560. Should custom exceptions extend Exception or RuntimeException?
1561. What is the best practice for custom exceptions?
1562. What should you include in custom exceptions?
1563. What is the naming convention for exceptions?
1564. What is the principle of exception handling?
1565. What is fail-fast vs fail-safe?
1566. What is defensive programming?
1567. When should you catch exceptions?
1568. When should you throw exceptions?
1569. What is exception swallowing?
1570. Why is exception swallowing bad?
1571. What is the empty catch block anti-pattern?
1572. What is logging in exception handling?
1573. What is rethrowing an exception?
1574. What is exception translation?
1575. What is exception wrapping?
1576. What is the multi-catch block (Java 7)?
1577. What is the syntax of multi-catch?
1578. What are the restrictions on multi-catch?
1579. What is the assertionError?
1580. What is OutOfMemoryError?
1581. What is StackOverflowError?
1582. What is NoClassDefFoundError?
1583. What is ExceptionInInitializerError?
1584. Can you catch Error?
1585. Should you catch Error?
1586. What is exception performance impact?
1587. Are exceptions expensive?
1588. What is the cost of creating exceptions?
1589. What is the cost of throwing exceptions?
1590. What is the cost of stack trace?
1591. How do you optimize exception handling?
1592. What is the return value in try-catch-finally?
1593. What happens if return in try and finally?
1594. What happens if exception in finally?
1595. Can finally override return value?
1596. What is exception handling best practices?
1597. What is the principle of catching specific exceptions?
1598. What is the proper exception hierarchy?
1599. When should you create custom exceptions?
1600. What is checked exception controversy?

### Multithreading Basics (Questions 1601-1700)

1601. What is a thread?
1602. What is a process?
1603. What is the difference between process and thread?
1604. What is multithreading?
1605. What is concurrency?
1606. What is parallelism?
1607. What is the difference between concurrency and parallelism?
1608. Why use multithreading?
1609. What are the benefits of multithreading?
1610. What are the challenges of multithreading?
1611. What is the Thread class?
1612. What is the Runnable interface?
1613. How do you create a thread?
1614. How do you extend Thread class?
1615. How do you implement Runnable interface?
1616. What is the difference between extending Thread and implementing Runnable?
1617. Which is better: Thread or Runnable?
1618. What is the start() method?
1619. What is the run() method?
1620. What is the difference between start() and run()?
1621. What happens if you call run() directly?
1622. Can you call start() multiple times?
1623. What is thread lifecycle?
1624. What are thread states?
1625. What is the NEW state?
1626. What is the RUNNABLE state?
1627. What is the BLOCKED state?
1628. What is the WAITING state?
1629. What is the TIMED_WAITING state?
1630. What is the TERMINATED state?
1631. What is the getState() method?
1632. What is the sleep() method?
1633. What is InterruptedException?
1634. What is the join() method?
1635. What does join() do?
1636. What is the yield() method?
1637. What does yield() do?
1638. What is thread priority?
1639. What is the getPriority() method?
1640. What is the setPriority() method?
1641. What are the priority constants?
1642. What is MIN_PRIORITY?
1643. What is NORM_PRIORITY?
1644. What is MAX_PRIORITY?
1645. Does priority guarantee execution order?
1646. What is thread scheduling?
1647. What is preemptive scheduling?
1648. What is time-slicing?
1649. What is the thread scheduler?
1650. What is context switching?
1651. What is the main thread?
1652. What is daemon thread?
1653. What is the difference between user thread and daemon thread?
1654. How do you create daemon thread?
1655. What is setDaemon() method?
1656. What is isDaemon() method?
1657. When should you use daemon threads?
1658. What happens when all user threads terminate?
1659. What is thread naming?
1660. What is the setName() method?
1661. What is the getName() method?
1662. What is the getId() method?
1663. What is the currentThread() method?
1664. What is the isAlive() method?
1665. What is the interrupt() method?
1666. What is thread interruption?
1667. What is the interrupted() method?
1668. What is the isInterrupted() method?
1669. What is the difference between interrupted() and isInterrupted()?
1670. How do you handle interruption?
1671. What is the proper way to stop a thread?
1672. Why is stop() method deprecated?
1673. What is the suspend() method (deprecated)?
1674. What is the resume() method (deprecated)?
1675. What is thread safety?
1676. What is race condition?
1677. What is critical section?
1678. What is mutual exclusion?
1679. What is synchronization?
1680. What is the synchronized keyword?
1681. What is synchronized method?
1682. What is synchronized block?
1683. What is the difference between synchronized method and block?
1684. What is intrinsic lock (monitor lock)?
1685. What is object-level locking?
1686. What is class-level locking?
1687. How do you synchronize static methods?
1688. What is the lock object in synchronized method?
1689. What is the lock object in synchronized block?
1690. What is reentrant synchronization?
1691. Can a thread acquire the same lock twice?
1692. What is deadlock?
1693. What causes deadlock?
1694. How do you avoid deadlock?
1695. What is livelock?
1696. What is starvation?
1697. What is the wait() method?
1698. What is the notify() method?
1699. What is the notifyAll() method?
1700. What is inter-thread communication?

## 🟡 Medium Level (Questions 1701-1900)

### Advanced Exception Handling (Questions 1701-1750)

1701. What is exception handling strategy?
1702. What is the difference between defensive and offensive programming?
1703. What is fail-fast iterator exception?
1704. What is ConcurrentModificationException in detail?
1705. How do you handle checked exceptions in lambda?
1706. What is sneaky throws?
1707. What is exception handling in streams?
1708. What is the UncheckedIOException?
1709. How do you convert checked to unchecked exceptions?
1710. What is the exception handling anti-pattern?
1711. What is exception as flow control anti-pattern?
1712. What is catch and log anti-pattern?
1713. What is exception handling in constructors?
1714. What is exception handling in static blocks?
1715. What is exception handling in finally block?
1716. What is exception handling in close() method?
1717. What is try-with-resources for multiple resources?
1718. What is the order of closing resources?
1719. What happens if close() throws exception?
1720. What is suppressed exception in try-with-resources?
1721. What is custom AutoCloseable implementation?
1722. What is idempotent close()?
1723. What is exception handling in inheritance?
1724. Can overriding method throw broader exceptions?
1725. Can overriding method throw new checked exceptions?
1726. Can overriding method throw fewer exceptions?
1727. What is covariant exception in overriding?
1728. What is exception handling in callbacks?
1729. What is exception handling in event listeners?
1730. What is global exception handler?
1731. What is Thread.UncaughtExceptionHandler?
1732. What is setUncaughtExceptionHandler()?
1733. What is setDefaultUncaughtExceptionHandler()?
1734. What is exception handling in thread pools?
1735. What is exception handling in ExecutorService?
1736. What is Future.get() exception?
1737. What is ExecutionException?
1738. What is exception handling in parallel streams?
1739. What is exception handling best practices summary?
1740. What is the principle of catching late, throwing early?
1741. What is exception handling in API design?
1742. What is checked exception in API controversy?
1743. What is exception documentation?
1744. What is the @throws Javadoc tag?
1745. What is exception handling in frameworks?
1746. What is Spring exception handling?
1747. What is exception translator pattern?
1748. What is exception handling performance tuning?
1749. What is fillInStackTrace() method?
1750. What is exception handling in production?

### Advanced Multithreading (Questions 1751-1850)

1751. What is the wait-notify mechanism in detail?
1752. Why must wait() be called in synchronized context?
1753. What is spurious wakeup?
1754. Why should wait() be in a loop?
1755. What is the difference between notify() and notifyAll()?
1756. When should you use notify() vs notifyAll()?
1757. What is producer-consumer problem?
1758. How do you implement producer-consumer with wait-notify?
1759. What is the BlockingQueue solution for producer-consumer?
1760. What is volatile keyword?
1761. What does volatile guarantee?
1762. What is visibility in multithreading?
1763. What is the happens-before relationship?
1764. What is the Java Memory Model (JMM)?
1765. What is working memory vs main memory?
1766. What is memory consistency error?
1767. What is the difference between synchronized and volatile?
1768. When should you use volatile?
1769. What is double-checked locking?
1770. What is the double-checked locking problem?
1771. How does volatile fix double-checked locking?
1772. What is the Lock interface?
1773. What is ReentrantLock?
1774. What is the difference between synchronized and ReentrantLock?
1775. What are the advantages of ReentrantLock?
1776. What is lock() method?
1777. What is unlock() method?
1778. What is tryLock() method?
1779. What is lockInterruptibly() method?
1780. What is fairness in ReentrantLock?
1781. What is the difference between fair and unfair lock?
1782. What is ReadWriteLock?
1783. What is ReentrantReadWriteLock?
1784. What is read lock?
1785. What is write lock?
1786. When should you use ReadWriteLock?
1787. What is StampedLock?
1788. What is optimistic reading in StampedLock?
1789. What is Condition interface?
1790. What is await() method?
1791. What is signal() method?
1792. What is signalAll() method?
1793. What is the difference between wait-notify and Condition?
1794. What is the Callable interface?
1795. What is the difference between Runnable and Callable?
1796. What is Future interface?
1797. What is the get() method in Future?
1798. What is the cancel() method in Future?
1799. What is the isDone() method?
1800. What is the isCancelled() method?
1801. What is ExecutorService?
1802. What is the Executor framework?
1803. What are the advantages of Executor framework?
1804. What is Executors utility class?
1805. What is newFixedThreadPool()?
1806. What is newCachedThreadPool()?
1807. What is newSingleThreadExecutor()?
1808. What is newScheduledThreadPool()?
1809. What is the difference between different thread pools?
1810. What is ThreadPoolExecutor?
1811. What are core pool size and maximum pool size?
1812. What is keep-alive time?
1813. What is the work queue in ThreadPoolExecutor?
1814. What is the rejection policy?
1815. What are the types of rejection policies?
1816. What is CallerRunsPolicy?
1817. What is AbortPolicy?
1818. What is DiscardPolicy?
1819. What is DiscardOldestPolicy?
1820. What is the shutdown() method?
1821. What is the shutdownNow() method?
1822. What is the difference between shutdown() and shutdownNow()?
1823. What is awaitTermination() method?
1824. What is ScheduledExecutorService?
1825. What is schedule() method?
1826. What is scheduleAtFixedRate() method?
1827. What is scheduleWithFixedDelay() method?
1828. What is the difference between fixed rate and fixed delay?
1829. What is CompletableFuture?
1830. What is asynchronous programming?
1831. What is supplyAsync() method?
1832. What is runAsync() method?
1833. What is thenApply() method?
1834. What is thenAccept() method?
1835. What is thenRun() method?
1836. What is thenCompose() method?
1837. What is thenCombine() method?
1838. What is allOf() method?
1839. What is anyOf() method?
1840. What is exceptionally() method?
1841. What is handle() method?
1842. What is whenComplete() method?
1843. What is join() vs get() in CompletableFuture?
1844. What is ForkJoinPool?
1845. What is work-stealing algorithm?
1846. What is RecursiveTask?
1847. What is RecursiveAction?
1848. What is the compute() method?
1849. What is fork() method?
1850. What is join() in ForkJoinTask?

### Concurrent Collections & Atomics (Questions 1851-1900)

1851. What are atomic variables?
1852. What is the java.util.concurrent.atomic package?
1853. What is AtomicInteger?
1854. What is get() in AtomicInteger?
1855. What is set() in AtomicInteger?
1856. What is getAndSet() method?
1857. What is getAndIncrement() method?
1858. What is incrementAndGet() method?
1859. What is compareAndSet() method?
1860. What is CAS (Compare-And-Swap) operation?
1861. What is lock-free programming?
1862. What is AtomicLong?
1863. What is AtomicBoolean?
1864. What is AtomicReference?
1865. What is AtomicReferenceArray?
1866. What is AtomicIntegerArray?
1867. What is LongAdder?
1868. What is LongAccumulator?
1869. What is the difference between AtomicLong and LongAdder?
1870. When should you use LongAdder?
1871. What is CountDownLatch?
1872. What is the countDown() method?
1873. What is the await() method in CountDownLatch?
1874. What is CyclicBarrier?
1875. What is the await() method in CyclicBarrier?
1876. What is the difference between CountDownLatch and CyclicBarrier?
1877. What is Semaphore?
1878. What is acquire() method?
1879. What is release() method?
1880. What is Exchanger?
1881. What is the exchange() method?
1882. What is Phaser?
1883. What is arriveAndAwaitAdvance() method?
1884. What is arriveAndDeregister() method?
1885. What is ConcurrentHashMap in detail?
1886. What is ConcurrentSkipListMap?
1887. What is ConcurrentLinkedQueue?
1888. What is ConcurrentLinkedDeque?
1889. What is CopyOnWriteArrayList?
1890. What is CopyOnWriteArraySet?
1891. What is BlockingQueue interface?
1892. What is ArrayBlockingQueue?
1893. What is LinkedBlockingQueue?
1894. What is PriorityBlockingQueue?
1895. What is DelayQueue?
1896. What is SynchronousQueue?
1897. What is TransferQueue?
1898. What is LinkedTransferQueue?
1899. What is BlockingDeque?
1900. What is LinkedBlockingDeque?

## 🔴 Advanced Level (Questions 1901-2000)

### Expert Multithreading (Questions 1901-1950)

1901. What is memory visibility problem in detail?
1902. What is instruction reordering?
1903. What is the as-if-serial semantics?
1904. What is the program order?
1905. What is synchronizes-with relationship?
1906. What is happens-before in detail?
1907. What are the happens-before rules?
1908. What is the volatile happens-before rule?
1909. What is the monitor lock rule?
1910. What is the thread start rule?
1911. What is the thread termination rule?
1912. What is the interruption rule?
1913. What is the finalizer rule?
1914. What is the transitivity rule?
1915. What is data race?
1916. What is benign race?
1917. What is publication safety?
1918. What is safe publication?
1919. What are the safe publication idioms?
1920. What is double-checked locking in detail?
1921. What is the singleton double-checked locking implementation?
1922. What is initialization safety?
1923. What is final field semantics?
1924. What is the guarantee for final fields?
1925. What is lazy initialization holder class idiom?
1926. What is thread confinement?
1927. What is stack confinement?
1928. What is ThreadLocal?
1929. What is the get() method in ThreadLocal?
1930. What is the set() method in ThreadLocal?
1931. What is the remove() method in ThreadLocal?
1932. What is the initialValue() method?
1933. What are the use cases for ThreadLocal?
1934. What is ThreadLocal memory leak?
1935. How do you prevent ThreadLocal memory leak?
1936. What is InheritableThreadLocal?
1937. What is thread pool sizing?
1938. What is the formula for optimal thread pool size?
1939. What is CPU-bound vs I/O-bound tasks?
1940. How do you size thread pool for CPU-bound tasks?
1941. How do you size thread pool for I/O-bound tasks?
1942. What is thread starvation deadlock?
1943. What is the dining philosophers problem?
1944. What is resource ordering for deadlock prevention?
1945. What is lock ordering?
1946. What is open call principle?
1947. What is tryLock with timeout for deadlock?
1948. What is thread dump analysis?
1949. What is thread monitoring?
1950. What is VisualVM?

### Performance & Best Practices (Questions 1951-2000)

1951. What is JMH (Java Microbenchmark Harness)?
1952. What is the cost of synchronization?
1953. What is the cost of volatile?
1954. What is the cost of atomic operations?
1955. What is the cost of CAS operations?
1956. What is false sharing?
1957. What is cache line?
1958. What is @Contended annotation?
1959. What is thread-safe singleton patterns comparison?
1960. What is concurrent algorithm design?
1961. What is non-blocking algorithm?
1962. What is lock-free stack?
1963. What is lock-free queue?
1964. What is ABA problem in detail?
1965. What is the solution to ABA problem?
1966. What is AtomicStampedReference?
1967. What is AtomicMarkableReference?
1968. What is software transactional memory?
1969. What is immutability for concurrency?
1970. What is concurrent data structure design?
1971. What is scaling in multithreading?
1972. What is Amdahl's law?
1973. What is Gustafson's law?
1974. What is parallel programming patterns?
1975. What is fork-join pattern?
1976. What is map-reduce pattern?
1977. What is pipeline pattern?
1978. What is actor model?
1979. What is reactive programming?
1980. What is backpressure?
1981. What is Reactor pattern?
1982. What is Proactor pattern?
1983. What is asynchronous I/O?
1984. What is NIO (New I/O)?
1985. What is selector in NIO?
1986. What is channel in NIO?
1987. What is buffer in NIO?
1988. What is virtual threads (Project Loom)?
1989. What is structured concurrency?
1990. What is the future of Java concurrency?
1991. What are best practices for concurrent programming?
1992. What is the principle of immutability?
1993. What is the principle of thread confinement?
1994. What is the principle of minimize sharing?
1995. What is the principle of stateless design?
1996. What is testing concurrent code?
1997. What is stress testing?
1998. What is race condition testing?
1999. What is code review for concurrency?
2000. What are common concurrency anti-patterns?

---

## Summary

This file covered 500 questions on:
- Exception handling basics and advanced concepts
- Multithreading fundamentals
- Thread synchronization
- Executor framework and thread pools
- Concurrent collections
- Atomic operations and lock-free programming
- Java Memory Model
- Performance and best practices

**Next File**: `05_DS_Arrays_Strings.md`

---

*Total Questions: 500 (Cumulative: 2,000)*
*Difficulty: Beginner (200) | Medium (200) | Advanced (100)*
