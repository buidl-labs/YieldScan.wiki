## Function of the page: 
The network details section of the app contains collated information about validators and nominators.

## Details:
**Nominators Tab**

The nominators tab contains information about approximate daily earnings, number of nominations (i.e. number of validators they're backing) and how much amount they have staked currently.

![Network Details - Nominators](https://i.imgur.com/Mzj0hh8.png)

**Validators Tab**

The validators tab contains collated on-chain information about the validators and allows users to filter validators by:

- **Number of nominators**
- **Own stake**
- **Other stake**
- **Commission**
- **Risk Level** (See [Risk Score Logic](#Risk-Score-Logic) for details on how this is calculated)

![Network Details - Validators](https://i.imgur.com/55gI1tN.png)

#### Filtering Mechanism Details

The following is a detailed explanation of what each attribute implies in terms of risk and reward. This can be useful for those users who prefer a DYOR approach to staking.



- **Number of nominators**
    
    Higher number of nominators indicates more people putting trust on the validator, but if too many people are staking on the same validator, it can lead to centralization and might also lead to reduced reward - because usually increased number of nominators leads to increased stake - but by no means is this necessary.

- **Own stake**

    Own stake is proportional to "skin-in-the-game" of the validator, but inversely proportional to reward.

- **Other stake**
    
    Higher stake by others indicates trustworthiness, but also decreases ROI.

- **Commission**

    Lower commission = more rewards given out to community, but some people may argue that when commission is too low, the validator is causing harm to smaller validators and hence might want to filter validators by customizing the minimum and maximum commission.

- **Risk level**
    
    We've used on-chain information like own stake, other stake, number of nominations, number of slashes, et al. to develop a risk score which rates validators between 0 to 1, 0 being lowest risk and 1 being highest risk.
    
    The filter mechanism allows users to put a maximum cap on the risk level to filter validators according to their personal risk appetite.
    
    For more details on how risk score is calculated, see [Risk Score Logic](#Risk-Score-Logic).