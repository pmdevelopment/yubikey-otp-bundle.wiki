## Setup

Override parameter within **config_test.yml**:

    parameters:
        pm_yubikey_otp.validation.class: PM\Bundle\YubikeyOtpBundle\Test\ValidationTestService

## Usage

To test a valid code response use `ValidationTestService::CODE_VALID` or `abcdefghijklmnopqrstuvqxyz`. A invalid code would be `ValidationTestService::CODE_INVALID` or any other string.
    