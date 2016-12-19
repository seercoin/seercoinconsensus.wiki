The block header consists of 2 headers.

## Primary Header

The format of the primary header is based on the Bitcoin header.  This allows Bitcoin mining hardware to be used to mine Seercoin blocks.

    uint32_le soft_fork_bitfield
    uint256_le hash_previous_block
    uint256_le hash_secondary_header
    uint32_le timestamp
    uint32_le bits
    uint32_le primary_nonce

### Soft-fork Bitfield

The soft-fork bitfield should be set to zero unless except when supporting a soft-fork.  SPV and full nodes should issue a warning if a soft fork is accepted.

### Hash Previous Block

This field is set to the hash of the previous block's primary header.  For the first block in the chain, this field is set to zero.

### Hash Secondary Header

This field is set to the hash of the block's secondary header.

### Timestamp

This is the 4 least significant bytes of the timestamp.  The timestamp is the number of seconds in Epoch time.

### Bits

This is the block hash target expressed in Bitcoin bits format.

### Primary Nonce

This is the primary nonce field and may be set to anything.

## Secondary Nonce

    uint256_le merkle_root
    uint256_le hash_highway
    uint8_le pool_bits
    uint256_le pool_nonce
    uint64_le fee_pool
    uint64_le circulation
    uint32_le block_height
    uint32_le timestamp_upper
    int16_le[10] timestamp_offsets

### Merkle Root

This stores the block and the witness merkle roots.

### Hash Previous Slow Block

Hash of the header of the most recent slow block.

### Hash Highway

Hash of the most recent block that has more leading zeros than the previous block.

### Pool Bits

This field and the pool nonce field allows pools to protect against block withholding attacks.

The digest of the block must be computed twice, first with the pool nonce as given and the second time with the pool_nonce field replaced with its own hash.

The first digest must be less than the pool bits target.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;LE_TO_INT(hash(primary header)) < 2<sup>256 - pool_bits</sup>

If pool_bits is set to zero, then this check is not necessary.  If it is non-zero, then it adds an additional requirement for the block to meet the proof of work requirement.

The digest of the block is defined as follows.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;INT_TO_LE(LE_TO_INT(hash(primary header after replacement)) / 2<sup>pool_bits</sup>)

### Pool Nonce

This field can be set to anything.  Pool operators should set it to a random value.

### Fee Pool

This field stores the total in the fee pool after this block.

### Circulation

The total number of currency in circulation.

### Block Height

The length of the block chain at this block.  The first block has a height of 1.

### Timestamp Upper

The upper four bytes of the timestamp.

### Timestamp Offsets

An array of timestamp offsets for the previous 10 blocks.  The timestamp for each block is equal to the sum of the offset and the timestamp of the current block.